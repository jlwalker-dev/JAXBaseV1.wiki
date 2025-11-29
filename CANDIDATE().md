CANDIDATE(nIndexNumber [,nWorkArea } cAlias])


Status
Slated for Version 1.0

Remarks
Returns a value of true (.T.) if the index is a candidate index.
Parameters
nIndexNumber
Numeric expression indicating the index to use.  Any index in JAXBase can be marked as candidate indexes.

nWorkArea
Numeric expression indicating the work area.

cAlias
Character expression indicating the table alias to query.


Example
* Demonstrate BOF()
CLEAR ALL
CLOSE ALL
SET EXCLUSIVE ON
SET CONSOLE ON
ACTIVATE CONSOLE
CLEAR


Return Value
Logical

Note
If workarea and table alias are omitted, the current workarea is used.

If nIndexNumber is less than 1, an error is generated.  If nIndexNumber goes beyond the scope of open indexes, it will return false (.F.).


See Also
INDEX Command
