RECNO([nWorkArea | cAlias])


Remarks
Returns the physical record under the current record pointer.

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
LOCATE FOR STATE="MN"
? RECNO()


Return Value
Numeric

Note
If no parameter is provided, the current work area is used.  If an alias is provided and not found, an error is generated.

See Also
FSIZE() Function
HEADER() Function
RECCOUNT() Function
RECSIZE() Function
