KEY(nIndexNumber [, nWorkArea | cAlias])


Status
Slated for Version 0.8

Remarks
Returns the expression used to create the index order.

Parameters
nIndexNumber
Numeric expression indicating which index to interrogate from the index list.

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

USE (_JAXFolder+"data\counties")
SET INDEX TO Counties_ByState
? KEY()


Return Value
Character

Note
If nIndexNumber is less than 0, an error is generated, while 0 returns the index currently in control.

If nIndexNumber is greater than the number of indexes open, the empty string is returned.

If no index or alias parameter is given, the current work area is assumed.  If an alias is provided and it is not found, an error is generated.

See Also
DESCENDING() Function
INDEX Command
REINDEX Command
SET INDEX Command
USE Command
