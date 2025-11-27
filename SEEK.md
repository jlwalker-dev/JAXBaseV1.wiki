SEEK eExpression 
[ORDER nIndexNumber | cIndexName] [ASCENDING | DESCENDING] 
[IN nWorkArea | cAlias] [SESSION nSession]


Status
Slated for Version 0.6
Remarks
SEEK uses an index to search for the expression in the indicated work area or table alias.

Parameters
eExpression
Expression matching the controlling index key.

ORDER nIndexNumber  | cIndexName
Numeric or character literal indicating the index number from the current index list or index name.

ASCENDING | DESCENDING
ASCENDING is the default sort order, DESCENDING sets the sort order in revers.

IN nWorkArea | cAlias
Numeric work area literal or character literal for alias name of table to use.

SESSION nSession
Numeric data session ID

Example
* Demonstrate
CLEAR ALL
CLOSE ALL
SET CONSOLE ON
ACTIVATE CONSOLE
CLEAR

USE (_JAXFolder+"data\polldata")
SEEK 203 ORDER PoolData_Precinct
BROWSE
