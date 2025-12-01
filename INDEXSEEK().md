INDEXSEEK(eExpression [, nWorkArea | cAlias [, nIndex | cIndexName [, nSession]])


Status
Slated for Version 0.8

Remarks
Performs a SEEK() function without moving the record pointer and returns the record number.

Parameters
eExpression
Expression that holds the value to search for in the index.

nWorkArea
Numeric expression indicating the work area to check.  0 or negative indicates the current work area.

cAlias
Character expression indicating the alias of the table to check.

nIndex
Index number from the open index list.  0 or negative means the current controlling index.

cIndexName
Index name from the open index list.

nSession
Session ID of work area or alias.  0 or negative means the current data session.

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
? RECNO(),state,county
? INDEXSEEK("YORK",0,"counties_name")
? RECNO(),state,county


 
Return Value
Numeric

Notes
If a match is not found, -1 is returned.

See Also
SEEK Command
SEEK() Function
