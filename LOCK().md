LOCK([nWorkArea | cAlias [,nRecord | ArrayName])


Status
Slated for Version 0.8

Remarks
Attempts to lock one or more records in a table.

Parameters
nWorkArea
Numeric expression indicating the work area to check.

cTableAlias
Character expression indicating the alias of the table to check.

nRecord
Numeric expression of the record to lock

ArrayName
Array containing numeric values of records to lock.

Example
* Demonstrate 
CLEAR ALL
CLOSE ALL
SET EXCLUSIVE ON
SET CONSOLE ON
ACTIVATE CONSOLE
CLEAR
 
USE (_JAXFolder+"data\Counties")
IF LOCK(10)
	? "Record 10 is locked"
ELSE
	? "Failed to lock record 10"
ENDIF

INKEY(15000)
UNLOCK ALL


Return Value
Logical

Note
Locking even a small number of records will take more time than locking the entire file.

Locking is additive, so if there are records already locked, they will remain locked as you add more to the list.

When passing an array, if even one record fails to lock or a value is greater than the current number of records or less than 0, none of the records will be locked and LOCK() will return a value of false (.F.).

The quickest way to unlock a number of records is to use the UNLOCK ALL command.

SET MULTILOCKS limits locks to one record if set ON.  If MULITLOCKS is OFF, then there is no limit.  

See Also
CLEAR Commands
CLOSE Commands
ISFLOCKED() Funciton
ISRLOCKED() Function
FLOCK() Function
RLOCK() Function
SET MULTILOCKS Command
SET REPROCESS Command
UNLOCK Command
USE Command
