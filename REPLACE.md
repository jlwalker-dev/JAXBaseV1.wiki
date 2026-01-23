REPLACE cField1 with eExpression1[, cField2 with eExpression2...] <br>
&nbsp;&nbsp;&nbsp;&nbsp;[SCOPE] [FOR lExpression1] [WHILE lExpression2]<br>
&nbsp;&nbsp;&nbsp;&nbsp;[IN nWorkArea | cAlias] [SESSION nSessionID]<br>


### Remarks
Updates records in a table.<br><br>

### Abbreviation
REPL<br><br>

### Parameters
**cField1 with eExpression1[, cField2 with eExpression2…]**<br>
Specifies the field name and the expression to update its value with.<br>

**Scope**
Specifies the range of records to use.  Only records that fall within the scope are used.  Scope clauses are: ALL, NEXT nRecords, RECORD nRecordNo, REST, and TOP nRecords.  The default scope is ALL.<br>

**FOR lExpr1**<br>
Logical expression used to filter what records are used.<br>

**WHILE lExpr2**<br>
Logical expression limiting the records used in AVERAGE while the expression is true.<br>

**IN nWorkArea | cAlias**<br>
Specifies the work area or table alias the REPLACE statement affects<br>

**SESSION nSessionID**<br>
Data session in which the work area or alias is to be found.<br>

### Example
>`* Demonstrate REPLACE`<br>
>`CLEAR ALL`<br>
>`CLOSE ALL`<br>
>`SET CONSOLE ON`<br>
>`ACTIVATE CONSOLE`<br>
>`CLEAR`<br>
>
>`CREATE TABLE TEST1 (Name C(20), Age I)`<br>
>`APPEND BLANK`<br>
>`REPLACE Name WITH 'John Smith',;`<br>
>`			  Age 	WITH 30`<br>
>
>`APPEND BLANK`<br>
>`REPLACE Name WITH 'John Dpe',;`<br>
>`			  Age 	WITH 33`<br>


 
### Note
It is must faster to put numerous cField WITH eExpression clauses into the command, separated by commas, than to have a separate REPLACE command for each.<br>

If you have multiple cField WITH eExpression clauses in the command, they must all be grouped together.<br>

The data type of the expression must be compatible with the data type of the field.<br>

If there is no table open in nWork area, or cAlias is not found, an error will be generated.<br><br>

### See Also
[[APPEND]] Command<br>
[[GATHER]] Command<br>
[[INSERT]] Command<br>
[[SCATTER]] Command<br>
[[JAXBase Concepts: Scope Clauses]]<br>
