DECENDING([cIndexName | nIndexNumber [,nWorkArea | cAlias]])


Status
Slated for Version 0.8

Remarks
Returns a value of true (.T.) if the indicated index or compound index tag is ordered in descending order.

Parameters
cIndexName
Character expression of an open index.  0 for the current selected index.

nIndexNumber
Numeric expression related to the list of open indexes.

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




Return Value
Logical

Note
DESCENDING() returns a value of true (.T) under two conditions.  
•	The selected index was created with the DESCENDING keyword and opened normally.
•	The selected index with opened with the DESCENDING keyword in a USE, SET INDEX, or SET ORDER command.

If you do not include any parameters, then DESCENDING() looks at the controlling index in the current workarea.

If there is no index currently selected, DESCENDING() returns a value of false (.F.).

See Also
INDEX Command
SET INDEX Command
SET ORDER Command
USE Command
