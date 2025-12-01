HEADER([nWorkArea | cAlias])


Status
Slated for Version 0.8

Remarks
Returns the HEADER class representing the header of the specified table or cursor.

Parameters
nWorkArea
Numeric expression indicating the work area to check.

cTableAlias
Character expression indicating the alias of the table to check.

Example
* Demonstrate HEADER()
CLEAR ALL
CLOSE ALL
SET EXCLUSIVE ON
SET CONSOLE ON
ACTIVATE CONSOLE
CLEAR

USE (JAXFolder+"data\counties.dbf")
? HEADER()


Return Value
Numeric

Note
If no parameter is given, the current work area is assumed.  If an alias is provided and it is not found, an error is generated.

See Also
FSIZE() Function
RECSIZE() Function
