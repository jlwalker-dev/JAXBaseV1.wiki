ISREADONLY([nWorkArea, cAlias])


Status
Slated for Version 0.8

Remarks
Returns a logical value to indicate if the table is read only.

Parameters
nWorkArea
Numeric expression indicating the work area to check.

cAlias
Character expression indicating the alias of the table to check.

Example
* Demonstrate 
CLEAR ALL
CLOSE ALL
SET EXCLUSIVE ON
SET CONSOLE ON
ACTIVATE CONSOLE
CLEAR

USE (_JAXFolder+"data\counties") READONLY
? ISREADONLY()

SELECT * FROM COUNTIES INTO CUROSOR MyCurs READONLY
? ISREADONLY("MyCurs")


Return Value
Logical

Note
A table or cursor must be opened or created with the READONLY keyword.

See Also
ISEXCLUSIVE() Function
SELECT Command
USE Command
