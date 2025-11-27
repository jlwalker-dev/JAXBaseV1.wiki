UNLOCK [RECORD nRecord] [IN nWorkArea | cAlias] [ALL]


Status
Slated for Version 0.8
Remarks
Releases a locked record, multiple records, a file lock on a table, or all locks on all open tables.

Parameters
RECORD nRecord
Numeric expression specifying record to unlock.

IN nWorkArea | cAlias
Numeric work area literal or character literal of alias name of table to unlock.

ALL
Releases all locks on all tables.

Example
* Demonstrate
CLEAR ALL
CLOSE ALL
SET CONSOLE ON
ACTIVATE CONSOLE
CLEAR

USE (_JAXFolder+"data\polldata")
? LOCK(0)
? RLOCK(5)
? ISFLOCKED()
UNOCK ALL
? ISFLOCKED()


Note
Specifying record 0 releases a header lock, otherwise releases a record lock for a specific record.

Record locks can only be released by the user that creates the locks.

See Also
FLOCK() Function
LOCK() Function
RLOCK() Function
