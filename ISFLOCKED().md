ISFLOCKED([nWorkArea | cAlias])


Status
Slated for Version 0.8

Remarks
Returns a value of true (.T.) if the table header is locked, otherwise returns a value of false (.F.).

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
? FLOCKED()	&& Returns .T.

SELECT * FROM COUNTIES FOR STATE="WY" INTO CURSOR WYNOT
? FLOCKED("WYNOT")	&& Cursor returns .T.

Return Value
Logical

Note
Tables opened with the EXCLUSIVE keyword, while EXCLUSIVE is set ON, all cursors, or a table with a lock on the header will all return a value of true (.T.) .

If the alias is not found, an error is generated.

See Also
FLOCK() Function
ISRLOCKED() Function
LOCK() Function
RLOCK() Function
SELECT SQL Command
USE Command
