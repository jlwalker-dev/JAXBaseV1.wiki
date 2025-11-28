RECALL [Scope] [FOR lExpression1] [WHILE lExpression2] [IN nWorkArea | cAlias]<br>


### Remarks
Removes the deletion mark from the specified records in the indicated work area or alias.<br><br>

### Parameters
**Scope**<br>
Specifies the range of records to use.  Only records that fall within the scope are used.  Scope clauses are: ALL, NEXT nRecords, RECORD nRecordNo, REST, and TOP nRecords.  The default scope is ALL.<br>

**FOR lExpression1**<br>
Logical expression used to filter what records are used.<br>

**WHILE lExpression2**<br>
Logical expression limiting the records searched to while the expression is true.<br>

**IN nWorkArea | cAlias**
Numeric work area literal or character literal for alias name of table to use.<br><br>

### Example
>`* Demonstrate RECALL`<br>
>`CLEAR ALL`<br>
>`CLOSE ALL`<br>
>`SET CONSOLE ON`<br>
>`ACTIVATE CONSOLE`<br>
>`CLEAR`<br>
>
>`CREATE TABLE Test1 (Name C(20))`<br>
>`INSERT INTO TEST1 (NAME) VALUES ("JOHN SMITH")`<br>
>`INSERT INTO TEST1 (NAME) VALUES ("JANE SMITH")`<br>
>`INSERT INTO TEST1 (NAME) VALUES ("JOHN DOE")`<br>
>`INSERT INTO TEST1 (NAME) VALUES ("JANE DOE")`<br>
>
>`DELETE ALL`<br>
>`COUNT TO A FOR DELETED()`<br>
>`? A,"deleted records"`<br>
>
>`GOTO TOP`<br>
>`RECALL`<br>
>`COUNT TO A FOR DELETED()`<br>
>`? A,"deleted records"`<br>

### See Also
[[COUNT]] Command<br>
[[CREATE TABLE]] Command<br>
[[DELETE]] Command<br>
[[DELETED()]] Function<br>
[[INSERT]] Command<br>
[[JAXBase Concepts: Scope Clauses]]<br>
