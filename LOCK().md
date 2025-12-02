LOCK([nWorkArea | cAlias [,nRecord | ArrayName])<br>


### Remarks
Attempts to lock one or more records in a table.<br><br>

### Parameters
**nWorkArea**<br>
Numeric expression indicating the work area to check.<br>

**cTableAlias**<br>
Character expression indicating the alias of the table to check.<br><br>

**nRecord**<br>
Numeric expression of the record to lock<br>

**ArrayName**
Array containing numeric values of records to lock.<br><br>

### Example

	* Demonstrate LOCK()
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


### Return Value
Logical<br><br>

### Note
Locking even a small number of records will take more time than locking the entire file.<br>

Locking is additive, so if there are records already locked, they will remain locked as you add more to the list.<br>

When passing an array, if even one record fails to lock or a value is greater than the current number of records or less than 0, none of the records will be locked and LOCK() will return a value of false (.F.).<br>

The quickest way to unlock a number of records is to use the UNLOCK ALL command.<br>

SET MULTILOCKS limits locks to one record if set ON.  If MULITLOCKS is OFF, then there is no limit.  <br><br>

### See Also
[[CLEAR]] Commands<br>
[[CLOSE]] Commands<br>
[[ISFLOCKED()]] Funciton<br>
[[ISRLOCKED()]] Function<br>
[[FLOCK()]] Function<br>
[[RLOCK()]] Function<br>
[[SET MULTILOCKS]] Command<br>
[[SET REPROCESS]] Command<br>
[[UNLOCK]] Command<br>
[[USE]] Command<br>
