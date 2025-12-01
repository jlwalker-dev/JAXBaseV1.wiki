FIELD(nFieldNumber [,WorkArea | cAlias])


Status
Slated for Version 0.6

Remarks
Returns the specified field name.

Parameters
nFieldNumber
A numeric expression indicating which field name from the field list to return.

nWorkArea
Numeric expression indicating the work area to check.

cTableAlias
Character expression indicating the alias of the table to check.

Example
* Demonstrate FIELD()
CLEAR ALL
CLOSE ALL
SET EXCLUSIVE ON
SET CONSOLE ON
ACTIVATE CONSOLE
CLEAR

USE (_JAXFolder+"data\counties")
? FIELD(1)
? FIELD(2)


Return Value
Character

Note
If there is no table open in the work area, an error is generated.

See Also
DISPLAY STRUCTURE Command
FCOUNT() Function
FSIZE() Function
