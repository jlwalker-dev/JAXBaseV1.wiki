ISRLCOCKED(nRecord [,nWorkArea | cAlias])


Status
Slated for Version 0.8

Remarks
Returns a true (.T.) value if the record is locked, otherwise returns false (.F.).

Parameters
nRecord
Numeric expression for physical record to check.  If nRecord is 0, or if there are no parameters, then it returns the lock status for the current record.

nWorkArea
Numeric expression indicating the work area to check.

cAlias
Character expression indicating the alias of the table to check.

Example
* Demonstrate 
CLEAR ALL
CLOSE ALL
SET EXCLUSIVE ON
SET CONSOLE ON
ACTIVATE CONSOLE
CLEAR

USE (_JAXFolder+"data\counties") EXLUSIVE

IF RLOCK()
? ISRLOCKED()
ENDIF


Return Value
Logical

 
Note
If nRecord is 0, or if there are no parameters, then it returns the lock status for the current record.

A record lock remains until an UNLOCK is given against it, the table is closed, or JAXBase terminates.

See Also
RLOCK()
FLOCK()
ISFLOCKED()
