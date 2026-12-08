# Relatório de Implementação — Tipo `DATE` no UFFSDB

**Branch base:** `feat_26_2`  
**Repositório:** `https://github.com/mteussng/uffsdb`

---

## 1. Estratégia Utilizada

Para adicionar suporte ao tipo de dado `DATE` no UFFSDB de forma eficiente em espaço e simples de comparar na cláusula `WHERE`, foram adotadas as seguintes decisões de projeto:

* **Identificador interno do tipo (`'T'`):**  
  Optou-se pelo caractere `'T'` (de *daTe*) para representar colunas `DATE` no dicionário de dados (`fs_schema.dat`) e nas estruturas em memória. O caractere `'D'` não foi utilizado pois já é reservado pelo SGBD para o tipo `DOUBLE`.

* **Armazenamento binário (`int` de 4 bytes — `YYYYMMDD`):**  
  Em vez de armazenar datas como strings de 10 ou 11 bytes nas páginas de disco (`tp_pagina`), cada data é convertida para um inteiro de 4 bytes no formato `YYYYMMDD` (por exemplo, `'2026-12-25'` é gravado como `20261225`).  
  * **Economia de espaço:** ocupa apenas 4 bytes por registro na página, igual a um `INT`.  
  * **Comparação direta:** a ordem numérica do inteiro `YYYYMMDD` corresponde exatamente à ordem cronológica, permitindo que todos os operadores relacionais (`=`, `!=`, `<`, `<=`, `>`, `>=`) na cláusula `WHERE` sejam avaliados por comparação direta de inteiros.

* **Formato de entrada e saída (ISO 8601 — `'YYYY-MM-DD'`):**  
  Nos comandos SQL (`INSERT`, `UPDATE`, `WHERE`), o usuário informa a data entre aspas simples no padrão `'YYYY-MM-DD'`. Como o literal já chega ao *parser* como token `STRING`, não há conflito léxico com strings comuns. Na exibição (`SELECT` e modo debug), o inteiro `YYYYMMDD` é reconvertido para `"YYYY-MM-DD"`.

* **Validação de datas:**  
  Toda data inserida, atualizada ou usada em filtros `WHERE` passa pela função `parseDate()`, que verifica:
  1. Comprimento exato (`10` caracteres, ou `12` quando delimitada por aspas simples no `WHERE`).
  2. Separadores `-` nas posições corretas (`YYYY-MM-DD`) e dígitos numéricos válidos.
  3. Intervalos válidos de ano ($\ge 1$), mês (`01` a `12`) e dia conforme o mês.
  4. Regra de **ano bissexto** para fevereiro (`29/02` aceito apenas em anos divisíveis por 4 e não por 100, ou divisíveis por 400).

---

## 2. Arquivos Criados e Alterados

### Arquivos Criados

| Arquivo | Descrição |
| :--- | :--- |
| **`Fonte/date.h`** | Declaração das funções utilitárias `parseDate()` e `formatDate()`. |
| **`Fonte/date.c`** | Implementação da validação de datas (incluindo anos bissextos), conversão `'YYYY-MM-DD'` $\rightarrow$ `int YYYYMMDD` e formatação `int YYYYMMDD` $\rightarrow$ `"YYYY-MM-DD"`. |

### Arquivos Alterados

| Arquivo | Alterações Realizadas |
| :--- | :--- |
| **`Fonte/macros.h`** | Adição do código de erro `#define ERRO_NO_TIPO_DATE -23`. |
| **`Fonte/interface/lex.l`** | Adição da regra léxica `(?i:DATE)` retornando o token `DATE` (acima da regra genérica `OBJECT`). |
| **`Fonte/interface/yacc.y`** | Declaração do `%token DATE` e inclusão da produção `DATE { setColumnTypeCreate('T'); }` na regra `type` do `CREATE TABLE`. |
| **`Fonte/dictionary.c`** | Ajuste em `insereValor()` para definir `nTam` corretamente quando `tipo == 'T'`; atualização em `printTable()` (`\t tabela`) para exibir `"date"` no esquema da tabela. |
| **`Fonte/sqlcommands.c`** | • `createTable()`: tamanho da coluna `'T'` definido como `sizeof(int)`.<br>• `typesCompatible()`: compatibilidade entre coluna `'T'` e valor `'S'`/`'T'`.<br>• `getInsertedValue()`: retorno de `COLUNA_NULL` quando uma coluna `DATE` é omitida no `INSERT`.<br>• `insert()` e `finalizaInsert()`: conversão de `'S'` para `'T'`, validação com `parseDate()` e escrita dos 4 bytes no `bufferTuple`.<br>• `verificaChavePK()` e `verificaChaveFK()`: suporte à comparação de chaves do tipo `'T'`.<br>• `adcResultado()` e `printConsulta()`: cópia do inteiro e impressão formatada via `formatDate()`.<br>• `validaTypesUpdate()` e `op_update()`: validação e gravação de datas no `UPDATE`.<br>• `novoResWhere()`: alocação correta de `int` para tokens `VALUE_DATE`. |
| **`Fonte/Expressao.h`** | Definição da constante `#define VALUE_DATE 12`. |
| **`Fonte/Expressao.c`** | • `buscaTipoObjecto()`: mapeamento de colunas `'T'` para `VALUE_DATE`.<br>• `validaExp()`: permissão de comparações `VALUE_DATE` com `VALUE_DATE`/`STRING` e bloqueio contra `VALUE_NUMBER`.<br>• `aritPosfixa()`: passagem de operandos `VALUE_DATE` para a expressão pós-fixa.<br>• `substitui()` e `converter()`: substituição da coluna pelo `int YYYYMMDD` com tipo `VALUE_DATE`.<br>• `relacoes()`: conversão de literais `STRING` via `parseDate()` e avaliação dos operadores `>`, `>=`, `<`, `<=`, `=`, `!=` entre inteiros `YYYYMMDD`. |
| **`Fonte/misc.c`** | Adição de `case 'T':` na função `drawline()` para impressão correta de blocos em modo debug e atualização do texto do comando `help()` incluindo `date`. |

---

## 3. Testes Executados

### Comandos SQL de Validação

```sql
CREATE DATABASE testdate;
\c testdate

CREATE TABLE eventos (id INT PRIMARY KEY, nome VARCHAR(20), dt DATE);
\t eventos

-- Inserções válidas (incluindo ano bissexto)
INSERT INTO eventos VALUES (1, 'natal', '2026-12-25');
INSERT INTO eventos VALUES (2, 'bissexto', '2024-02-29');
INSERT INTO eventos VALUES (3, 'ano_novo', '2027-01-01');

-- Inserções inválidas (devem ser rejeitadas)
INSERT INTO eventos VALUES (4, 'invalida1', '2026-02-29');
INSERT INTO eventos VALUES (5, 'invalida2', '2026-13-01');
INSERT INTO eventos VALUES (6, 'invalida3', '07/12/2026');

-- Consultas com e sem cláusula WHERE
SELECT * FROM eventos;
SELECT * FROM eventos WHERE dt = '2026-12-25';
SELECT * FROM eventos WHERE dt > '2026-01-01';
SELECT * FROM eventos WHERE dt <= '2026-12-25';
SELECT * FROM eventos WHERE dt >= '2024-02-29' AND dt < '2027-01-01';

-- Atualização de data
UPDATE eventos SET dt = '2026-12-31' WHERE id = 1;
SELECT * FROM eventos;
\exit

==========================================================
RESULTADOS DOS TESTES:
mteussng@urubuntuzao:~/uffsdb/Fonte$ ./uffsdb
CREATE DATABASE
uffsdb (16.2).
Type "help" for help or "implement" for seeing what is or not is implemented in this project.

You are now connected to database "uffsdb" as user "uffsdb".
uffsdb=# CREATE DATABASE testdate;
CREATE DATABASE
uffsdb=# \c testdate
You are now connected to database "testdate" as user "uffsdb".
testdate=# CREATE TABLE eventos (id INT PRIMARY KEY, nome VARCHAR(20), dt DATE);
CREATE TABLE
testdate=# \t eventos
	  Table "public.eventos"
 Column             | Type         | Modifiers 
--------------------+--------------+-----------
  id                |  integer     | not null   
  nome              |  varchar(20) | null       
  dt                |  date        | null       
Indexes:
	"eventos_pkey" PRIMARY KEY (id)

testdate=# INSERT INTO eventos VALUES (1, 'natal', '2026-12-25');
INSERT 0 1
testdate=# INSERT INTO eventos VALUES (2, 'bissexto', '2024-02-29');
INSERT 0 1
testdate=# INSERT INTO eventos VALUES (3, 'ano_novo', '2027-01-01');
INSERT 0 1
testdate=# INSERT INTO eventos VALUES (4, 'invalida1', '2026-02-29');
ERROR: invalid date value "2026-02-29" for column "dt" (expected format: YYYY-MM-DD).
testdate=# INSERT INTO eventos VALUES (5, 'invalida2', '2026-13-01');
ERROR: invalid date value "2026-13-01" for column "dt" (expected format: YYYY-MM-DD).
testdate=# INSERT INTO eventos VALUES (6, 'invalida3', '07/12/2026');
ERROR: invalid date value "07/12/2026" for column "dt" (expected format: YYYY-MM-DD).
testdate=# SELECT * FROM eventos;
 id         | nome                 | dt         
------------+----------------------+------------
 1          | natal                | 2026-12-25 
 2          | bissexto             | 2024-02-29 
 3          | ano_novo             | 2027-01-01 

 3 Rows.
testdate=# SELECT * FROM eventos WHERE dt = '2026-12-25';
 id         | nome                 | dt         
------------+----------------------+------------
 1          | natal                | 2026-12-25 

 1 Row.
testdate=# SELECT * FROM eventos WHERE dt > '2026-01-01';
 id         | nome                 | dt         
------------+----------------------+------------
 1          | natal                | 2026-12-25 
 3          | ano_novo             | 2027-01-01 

 2 Rows.
testdate=# SELECT * FROM eventos WHERE dt <= '2026-12-25';
 id         | nome                 | dt         
------------+----------------------+------------
 1          | natal                | 2026-12-25 
 2          | bissexto             | 2024-02-29 

 2 Rows.
testdate=# SELECT * FROM eventos WHERE dt >= '2024-02-29' AND dt < '2027-01-01';
 id         | nome                 | dt         
------------+----------------------+------------
 1          | natal                | 2026-12-25 
 2          | bissexto             | 2024-02-29 

 2 Rows
