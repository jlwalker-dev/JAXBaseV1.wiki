FOR(nIndexNumber [, nWorkArea | cAlias])


Status
Slated for Version 0.8

Remarks
Returns the FOR filter expression for the specified index.

Parameters
nIndexNumber
Numeric expression indicating which index to interrogate from the index list.

nWorkArea
Numeric expression indicating the work area to check.

cTableAlias
Character expression indicating the alias of the table to check.

Example
* Demonstrate FOR()
CLEAR ALL
CLOSE ALL
SET EXCLUSIVE ON
SET CONSOLE ON
ACTIVATE CONSOLE
CLEAR

USE (_JAXFolder+"data\counties.dbf")
SET INDEX TO COUNTIES_STATE
SET INDEX TO COUNTIES_NAME

? FOR(2)

Return Value
Charcter

Note
If the second parameter is not provided, the current work area is use.

If an alias is given and not found, an error is generated.

If there is no index open or the nIndexNumber goes beyond the limits of the index list, and empty character value is returned.

See Also
INDEX Command
