RECALL [Scope] [FOR lExpression1] [WHILE lExpression2] [IN nWorkArea | cAlias)


Remarks
Removes the deletion mark from the specified records in the indicated work area or alias.

Parameters
Scope
Specifies the range of records to use.  Only records that fall within the scope are used.  Scope clauses are: ALL, NEXT nRecords, RECORD nRecordNo, REST, and TOP nRecords.  The default scope is ALL.

FOR lExpression1
Logical expression used to filter what records are used.

WHILE lExpression2
Logical expression limiting the records searched to while the expression is true.

IN nWorkArea | cAlias
Numeric work area literal or character literal for alias name of table to use.

Example
* Demonstrate
CLEAR ALL
CLOSE ALL
SET CONSOLE ON
ACTIVATE CONSOLE
CLEAR

CREATE TABLE Test1 (Name C(20))
INSERT INTO TEST1 (NAME) VALUES ("JOHN SMITH")
INSERT INTO TEST1 (NAME) VALUES ("JANE SMITH")
INSERT INTO TEST1 (NAME) VALUES ("JOHN DOE")
INSERT INTO TEST1 (NAME) VALUES ("JANE DOE")

DELETE ALL
COUNT TO A FOR DELETED()
? A,"deleted records"

GOTO TOP
RECALL
COUNT TO A FOR DELETED()
? A,"deleted records"

See Also
COUNT Command
CREATE TABLE Command
DELETE Command
DELETED() Function
INSERT Command
JAXBase Concepts: Scope Clauses
