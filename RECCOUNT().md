RECCOUNT([nWorkArea | cAlias])


Remarks
Returns the number of records in the specified table.

Parameters
nWorkArea
Numeric expression indicating the work area to check.

cTableAlias
Character expression indicating the alias of the table to check.

Example
* Demonstrate 
CLEAR ALL
CLOSE ALL
SET CONSOLE ON
ACTIVATE CONSOLE
CLEAR

USE (_JAXFolder+"data\counties")
? RECCOUNT()


Return Value
Numeric

Note
If no parameter is provided, the current work area is used.  If an alias is provided and not found, an error is generated.

See Also
FSIZE() Function
HEADER() Function
RECNO() Function
RECSIZE() Function
