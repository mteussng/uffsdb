# Tipo DATE no UFFSDB: o que foi alterado e por quê

Este documento explica cada alteração feita para suportar o tipo `DATE`. Para cada uma, mostra **onde** está no código, **por que** foi feita daquela forma e **o que muda na interface**, ou seja, o que aconteceria sem ela.

> Os caminhos são relativos à raiz do projeto. Os números de linha se referem à versão atual de `Fonte/`.

---

## A ideia central

Uma data é gravada como um **`int` no formato `YYYYMMDD`**. Por exemplo, `'2024-01-15'` vira o número `20240115`, que ocupa 4 bytes no disco.

- **Por que assim:** comparar esses números dá a mesma ordem que comparar as datas (`20240115 > 19951231`), então `<`, `>` e `=` viram comparação de inteiros. Para mostrar na tela é só desmontar o número: `/10000` dá o ano, `/100 % 100` dá o mês e `% 100` dá o dia.
- **Código do tipo: `'T'`.** Cada tipo do uffsdb é identificado por uma letra, e a `'D'` já é usada pelo `double`.
- **Formato aceito:** apenas `'YYYY-MM-DD'`, entre aspas simples.

---

## 1. `Fonte/date.c` / `Fonte/date.h`: funções auxiliares

| Função | O que faz |
|---|---|
| `parseDate(str, &out)` | Confere se o texto é uma data real no formato `YYYY-MM-DD`: tamanho, hífens, só dígitos, mês de 1 a 12, dia válido para o mês e 29/02 só em ano bissexto. Aceita o texto com ou sem aspas. Devolve 1 se for válida e grava o `YYYYMMDD` em `out`. |
| `formatDate(int, buf)` | Faz o caminho inverso: transforma `20240115` em `"2024-01-15"`. |

Ignorar as aspas é importante porque no WHERE o literal chega como `'2024-01-15'`, com as aspas.

**Na interface:** são essas funções que recusam `'2023-02-29'` e que fazem a data aparecer formatada.

---

## 2. Reconhecer a palavra `date` no SQL

- **`Fonte/interface/lex.l:40`**: o lexer passa a reconhecer a palavra `DATE`, em maiúsculas ou minúsculas.
- **`Fonte/interface/yacc.y:53` e `:181`**: o token `DATE` foi declarado e a regra de tipo ganhou a opção `| DATE {setColumnTypeCreate('T');}`.

**Na interface:** sem isso, `create table ... nasc date` daria **syntax error**.

---

## 3. CREATE TABLE

- **`Fonte/sqlcommands.c:1810` (`createTable`)**: `size = sizeof(int)` para colunas `'T'`.
  **Por quê:** o tamanho de cada coluna define em que posição as colunas seguintes ficam dentro da tupla. Sem isso o tamanho seria 0 e os dados das outras colunas ficariam corrompidos.
- **`Fonte/dictionary.c:1053` (`printTable`)**: escreve `date` quando o tipo é `'T'`.
  **Na interface:** o `\t pessoa` mostra o tipo `date`. Sem isso, o campo Type ficaria vazio.

---

## 4. INSERT

O valor percorre várias etapas até ser gravado, e cada uma precisou conhecer o tipo date.

1. **`typesCompatible` (`Fonte/sqlcommands.c:70`)**: o parser classifica `'2024-01-15'` como **string** (`'S'`), então foi liberada a combinação "coluna T recebe S".
   **Sem isso:** `ERROR: data type invalid ... (expected: T, received: S)` em **todo** insert de data.

2. **`getInsertedValue` (`Fonte/sqlcommands.c:178`)**: se a coluna date não estiver no INSERT, ela recebe **NULL**.
   **Por quê:** para os outros tipos o padrão é `0` ou `""`, e `""` não é uma data válida.
   **Na interface:** `insert into pessoa (id, nome) values (5, 'Eva')` funciona e mostra `NULL`.

3. **`insert()` (`Fonte/sqlcommands.c:780`, `:820`, `:837`)**: existem dois caminhos, INSERT **com** lista de colunas e INSERT **sem** lista. Nos dois foi adicionado `!parseDate(...)`, que mostra `ERROR: invalid date value "..." (expected format: YYYY-MM-DD)`.
   - Em `:820`, o tipo do valor é trocado de `'S'` para `'T'`. No caminho sem lista de colunas, o código exige que o tipo do valor seja **igual** ao da coluna. Sem essa troca, o insert cairia no erro de tipo inválido.

   **Na interface:** a data inválida é recusada logo no começo, com uma mensagem clara, antes de mexer no disco.

4. **`insereValor` (`Fonte/dictionary.c:883`)**: nessa etapa a data ainda é **texto**, então o espaço é reservado pelo tamanho da string, como já era feito para `'C'`.
   **Sem isso:** seriam reservados só 4 bytes (o tamanho do int), e copiar a string de 10 caracteres estouraria o buffer.

5. **`finalizaInsert` (`Fonte/sqlcommands.c:692`)**: é aqui que o texto vira `int` (`parseDate`) e os 4 bytes são gravados na tupla. Se o valor for NULL, grava 0; esse 0 nunca é lido, porque o byte de NULL da coluna indica que ela está vazia.
   - Se mesmo assim chegar uma data inválida, o insert é abortado com `ERRO_NO_TIPO_DATE`, um novo código de erro (`-23`) definido em `Fonte/macros.h:31`. É uma segunda verificação de segurança.

---

## 5. PRIMARY KEY e FOREIGN KEY

- **`verificaChavePK` (`Fonte/sqlcommands.c:377`)** e **`verificaChaveFK` (`Fonte/sqlcommands.c:285`)**: comparam o `int` gravado com o literal convertido por `parseDate`.

  **Sem isso:**
  - **FK:** o `else` final devolve `ERRO_CHAVE_ESTRANGEIRA` direto, então **toda** FK para uma coluna date falharia.
  - **PK:** a varredura linear não detectaria datas repetidas.

  **Na interface:** `insert into evento values (2, '2024-12-26')` dá `invalid reference`, e um Natal repetido em `feriado` dá `duplicated key`.

---

## 6. SELECT: mostrar a data

O resultado de um SELECT é montado numa lista de tokens e depois impresso.

- **`adcResultado` (`Fonte/sqlcommands.c:1090`)**: copia os 4 bytes da coluna para o token do resultado.
  **Sem isso:** o token ficaria vazio e a impressão acessaria memória sem valor, com risco de lixo na tela ou crash.
- **`printConsulta` (`Fonte/sqlcommands.c:1036`)**: chama `formatDate` e imprime `2024-01-15`.
  **Sem isso:** a coluna date sairia **em branco** no `select *`.
- **`drawline` (`Fonte/misc.c:116`)**: faz o mesmo na rotina de impressão de páginas do buffer (`Fonte/buffer.c:36`), que é outro caminho de impressão. O `help()` (`Fonte/misc.c:186`) também passou a listar `date`.

---

## 7. WHERE: comparar datas

Para cada tupla, o WHERE passa por estas etapas: **checar tipos → trocar o nome da coluna pelo valor → montar a expressão pós-fixa → avaliar as comparações**. Foi criado um novo id de token, `VALUE_DATE = 12` (`Fonte/Expressao.h:16`).

| Onde | O que mudou | O que acontecia sem isso |
|---|---|---|
| `buscaTipoObjecto` / `validaExp` (`Fonte/Expressao.c:46`, `:56`) | Coluna `'T'` passa a ter o tipo `VALUE_DATE`. Comparar **date com número** é proibido. | `nasc = 5` compararia 20240115 com 5. Com a mudança, mostra `Operação entre tipos diferentes inválida`. É por isso que `nasc + 30` não funciona. |
| `substitui` + `converter` (`Fonte/Expressao.c:179`, `:206`) | Trocam o nome `nasc` pelo `int` daquela tupla, com o id `VALUE_DATE`. | A data seria lida como `double`, ou seja, bytes interpretados errado. |
| `aritPosfixa` (`Fonte/Expressao.c:94`) | `VALUE_DATE` passa a contar como operando. | O token da data seria **descartado** e a expressão ficaria quebrada. |
| `novoResWhere` (`Fonte/sqlcommands.c:940`) | Copia o token como `int`. | O token cairia no `else` do BOOLEANO e só **1 byte** da data seria copiado. |
| `relacoes` (`Fonte/Expressao.c:237`, `:243`) | Se algum dos lados é `VALUE_DATE`, os dois lados viram `int` (o literal passa pelo `parseDate`) e são comparados com `> >= < <= = !=`. | A comparação usaria a lógica de string ou de double em cima de um ponteiro para int, e o resultado sairia errado. |

**Na interface:** `where nasc >= '1995-08-15' and nasc <= '2000-12-31'` retorna as linhas certas.

> ⚠️ **Por que o erro aparece repetido:** o `parseDate` do literal roda **dentro de `relacoes`**, que é chamada **uma vez por tupla**. Por isso uma data inválida no WHERE mostra a mensagem N vezes, uma para cada linha da tabela.

---

## 8. UPDATE

- **`validaTypesUpdate` (`Fonte/sqlcommands.c:1322`)**: valida a nova data **antes** de alterar qualquer linha.
  **Na interface:** mostra `expects valid date` e `UPDATE aborted`, e a tabela não é alterada.
- **`op_update` (`Fonte/sqlcommands.c:1398`)**: converte o texto para `int` e grava os 4 bytes no lugar certo dentro da página.
  **Sem isso:** o update cairia no `else` genérico, que trata o valor como string, e gravaria o texto `"2001-..."` em cima dos 4 bytes. Isso corromperia a data e a coluna seguinte.

---

## Resumo do caminho de um valor

```
'2024-01-15' no SQL
  → lex/yacc reconhecem (string 'S')
  → typesCompatible aceita S em coluna T
  → insert() valida com parseDate
  → finalizaInsert grava int 20240115 (4 bytes)
  → SELECT: adcResultado copia o int → printConsulta/formatDate → "2024-01-15"
  → WHERE: substitui/converter → relacoes compara int com int
```

---

## Limitações conhecidas

| Caso | Comportamento |
|---|---|
| `'15/08/1995'` (formato brasileiro) | Recusado, porque só aceita `YYYY-MM-DD` |
| `where nasc + 30 > '2024-02-01'` | Erro "Operação entre tipos diferentes inválida" (não faz contas com datas) |
| Data inválida no WHERE | A mensagem de erro aparece uma vez por linha da tabela |
| `where nasc = 5` | Recusado por misturar date com número (a mensagem também se repete a cada linha) |
