RLOCK([nWorkArea | cAlias [, cRecordList | nRecord | Array]])


Status
Slated for Version 0.8

Remarks
Attempt to lock records in a table.

Parameters
nWorkArea
Numeric expression indicating the work area to check.

cTableAlias
Character expression indicating the alias of the table to check.

cRecordList
Character expression holding one or more record numbers delimited with commas.

nRecord
Numeric expression holding the record number to lock.

Array
An array of numbers which correspond to the records to lock.

Example
* Demonstrate 
CLEAR ALL
CLOSE ALL
SET EXCLUSIVE ON
SET CONSOLE ON
ACTIVATE CONSOLE
CLEAR

USE (_JAXFolder+"data\counties")
IF RLOCK(0,"1,2,3")
	? "Successful lock"
ELSE
	? "Failed to lock"
ENDIF


Return Value
Logical

Note
If multiple records are being locked, then all must successfully lock, otherwise none will lock and a value of false (.F.) will be returned.

SET MULTILOCKS affects how many records you can lock.  If set ON then you can only lock one record.

A lock stays in effect until released, the table is closed, or JAXBase terminates.

A lock can only be released by the user who sets it.

See Also
CLEAR Commands
CLOSE Commands
FLOCK() Function
ISFLOCKED() Function
ISRLOCKED() Funtion
LOCK() Function
SET MULTILOCKS Command
SET REPROCESS Command
