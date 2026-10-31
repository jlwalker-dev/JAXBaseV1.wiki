RLOCK([nWorkArea | cAlias [, cRecordList | nRecord | Array]])


### Status
Slated for Version 0.8<br>

<br>

### Remarks
Attempt to lock records in a table.<br>

<br>

### Parameters
**nWorkArea**<br>
Numeric expression indicating the work area to check.<br>

**cTableAlias**<br>
Character expression indicating the alias of the table to check.<br>

**cRecordList**<br>
Character expression holding one or more record numbers delimited with commas.<br>

**nRecord**<br>
Numeric expression holding the record number to lock.<br>

**Array**<br>
An array of numbers which correspond to the records to lock.<br>

<br>

### Example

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


<br>

### Return Value
Logical<br>

<br>

### Note
If multiple records are being locked, then all must successfully lock, otherwise none will lock and a value of false (.F.) will be returned.<br>

SET MULTILOCKS affects how many records you can lock.  If set ON then you can only lock one record.<br>

A lock stays in effect until released, the table is closed, or JAXBase terminates.<br>

A lock can only be released by the user who sets it.<br>

<br>

### See Also
[[CLEAR]] Commands<br>
[[CLOSE Commands]]<br>
[[FLOCK()]] Function<br>
[[ISFLOCKED()]] Function<br>
[[ISRLOCKED()]] Funtion<br>
[[LOCK()]] Function<br>
[[SET MULTILOCKS]] Command<br>
[[SET REPROCESS]] Command<br>
