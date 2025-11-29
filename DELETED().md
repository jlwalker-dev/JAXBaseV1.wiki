DELETED([nWorkArea | cAlias])


Remarks
Returns whether the current record is deleted.

Parameters
nWorkArea
Numeric expression indicating the work area to check.

cTableAlias
Character expression indicating the alias of the table to check.

Example
* Demonstrate 
CLEAR ALL
CLOSE ALL
SET EXCLUSIVE ON
SET CONSOLE ON
ACTIVATE CONSOLE
CLEAR

USE (_JAXFolder+"data\counties")
GOTO TOP
DELETE
? DELETED()	&& Returns .T.
RECALL
? DELETED()	&& Returns .F.


Return Value
Logical

Note
Only local tables and cursors from tables or SQL tables can be queried with DELETED().

DELETED() returns a value of True (.T.) if the current record is marked for deletion.

See Also
DELETE Command
PACK Command
RECALL Command
SET DELETED Command
