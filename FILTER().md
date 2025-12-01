FILTER(nWorkArea | cAlias)


Status
Slated for Version 0.8

Remarks
Returns the current filter to the specified work area or alias.

Parameters
nWorkArea
Numeric expression indicating the work area to check.

cTableAlias
Character expression indicating the alias of the table to check.

Example
* Demonstrate FILTER()
CLEAR ALL
CLOSE ALL
SET EXCLUSIVE ON
SET CONSOLE ON
ACTIVATE CONSOLE
CLEAR

USE (_JAXFolder+"data\counties.dbf")
SET FILTER TO State="WI"
? FILTER()
COUNT TO A
? RECCOUNT(), A


Return Value
Character

Note
If an alias is given and it does not exist, an error is generated.  If a work area is given or the parameter omitted, and there is no open table, then an empty character string is returned.

See Also
SET FILTER Command
Filter Property
