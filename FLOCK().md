FLOCK(nWorkArea | cAlias)


Status
Slated for Version 0.8

Remarks
Attempts to lock the specified DBF table.

Parameters
nWorkArea
Numeric expression indicating the work area to check.

cTableAlias
Character expression indicating the alias of the table to check.

Example
* Demonstrate FLOCK()
CLEAR ALL
CLOSE ALL
SET EXCLUSIVE ON
SET CONSOLE ON
ACTIVATE CONSOLE
CLEAR

USE (_JAXFolder+"data\counties.dbf")

IF FLOCK()
	? "FILE IS LOCKED"
ELSE
	? "FAILED TO LOCK"
ENDIF

CLOSE ALL


Return Value
Logical

Note
When a table is locked, the table is available to the program that placed the lock. Other users on the network have read-only access to the table. To lock a table and prevent access by other users, see SET EXCLUSIVE Command and USE Command.

A table remains locked until it is unlocked. The table can be unlocked by UNLOCK, closing the table, or quitting JAXBase. Tables can be closed with USE, CLEAR ALL, or CLOSE DATABASES.

By default, FLOCK( ) attempts to lock a table once. Use SET REPROCESS to automatically retry a table lock when the first attempt fails. SET REPROCESS determines the number of lock attempts, or the length of time during which lock attempts are made when the initial lock attempt is unsuccessful.

A table is locked only when an explicit FLOCK() is placed against it.

Care must be taken when attempting to lock two or more tables as it is possible that someone on the network may be attempting to place locks on multiple tables at the same time and a death lock occurs.  For an example of death locks and how to avoid them, look at the deathlock.prg program in SAMPLES.

See Also
CLEAR Commands
CLOSE DATABASES Command
CLOSE TABLES Command
ISFLOCKED() Function
ISRLOCKED() Function
LOCK() Function
RLOCK() Function
UNLOCK Command
USE
