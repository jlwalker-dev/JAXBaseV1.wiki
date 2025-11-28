REPLACE cField1 with eExpression1[, cField2 with eExpression2...] 
[SCOPE] [FOR lExpression1] [WHILE lExpression2]
[IN nWorkArea | cAlias]


Remarks
Updates records in a table.

Abbreviation
REPL

Parameters
cField1 with eExpression1[, cField2 with eExpression2…]
Specifies the field name and the expression to update its value with.

Scope
Specifies the range of records to use.  Only records that fall within the scope are used.  Scope clauses are: ALL, NEXT nRecords, RECORD nRecordNo, REST, and TOP nRecords.  The default scope is ALL.

FOR lExpr1
Logical expression used to filter what records are used.

WHILE lExpr2
Logical expression limiting the records used in AVERAGE while the expression is true.

IN nWorkArea | cAlias
Specifies the work area or table alias the replace statement affects

Example
* Demonstrate
CLEAR ALL
CLOSE ALL
SET CONSOLE ON
ACTIVATE CONSOLE
CLEAR

CREATE TABLE TEST1 (Name C(20), Age I)
APPEND BLANK
REPLACE Name WITH 'John Smith',;
	 Age 	WITH 30

APPEND BLANK
REPLACE Name WITH 'John Dpe',;
	 Age 	WITH 33


 
Note
It is must faster to put numerous cField WITH eExpression clauses into the command, separated by commas, than to have a separate REPLACE command for each.

If you have multiple cField WITH eExpression clauses in the command, they must all be grouped together.

The data type of the expression must be compatible with the data type of the field.

If there is no table open in nWork area, or cAlias is not found, an error will be generated.

See Also
APPEND Command
GATHER Command
INSERT Command
SCATTER Command
JAXBase Concepts: Scope Clauses
