SEEK(eExpression [, nWorkArea | cAlias [, nIndex | cIndexName [, nSession]]])


Status
Slated for Version 0.6

Remarks
Searches an indexed table for the first match of a record whose index key matches the provided eExpression.

Parameters
eExpression
Expression that holds the value to search for in the index.

nWorkArea
Numeric expression indicating the work area to check. 0 or negative number indicates current work area.

cAlias
Character expression indicating the alias of the table to check.

nIndex
Index number from the open index list. 0 or negative indicates current controlling index.

cIndexName
Index name from the open index list.

nSession
Session ID containing work area or alias.  0 or negative indicates current data session.

 
Example
* Demonstrate 
CLEAR ALL
CLOSE ALL
SET EXCLUSIVE ON
SET CONSOLE ON
ACTIVATE CONSOLE
CLEAR

USE (_JAXFolder+"data\counties")
SET INDEX TO COUNTY_NAME

* The following returns true and the record
* pointer now points at the first YORK county
* record in the table
? SEEK("YORK")
? RECNO(),state,county


Return Value
Logical

Note
You can only SEEK() on a table that has an open index.

eExpression must be the same type as the key expression in the searched index.

If SET NEAR is ON then if SEEK() fails to find the correct record, the next closest value is selected, otherwise the record pointer is placed after the end of file.

During the execution of the SEEK(), the data session and work area may change as needed, but will return to the original settings upon successful completion of the SEEK command.


See Also
EOF() Function
FOUND() Function
INDEXSEEK() Function
LOCATE Command
Seek Command
SET NEAR Command
SET KEY Command
