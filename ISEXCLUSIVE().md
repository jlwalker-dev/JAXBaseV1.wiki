ISEXCLUSIVE([nWorkArea | cAlias])


Status
Slated for Version 0.8

Remarks
Returns a logical true (.T.) if the table is opened in exclusive mode.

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

USE (_JAXFolder+"data\counties") EXLUSIVE
? ISEXCLUSIVE()


Return Value
Logical

Note
A table must be opened using the EXCLUSIVE keyword or while SET EXCLUSIVE is set ON.

Cursors, by their nature, are always opened in EXCLUSIVE mode and ISEXCLUSIVE() will always return a true (.T.) for a cursor.

See Also
SET EXCLUSIVE Command
USE Command
