ISRLCOCKED(nRecord [,nWorkArea | cAlias])<br>


### Remarks
Returns a true (.T.) value if the record is locked, otherwise returns false (.F.).<br><br>

### Parameters
**nRecord**<br>
Numeric expression for physical record to check.  If nRecord is 0, or if there are no parameters, then it returns the lock status for the current record.<br>

**nWorkArea**<br>
Numeric expression indicating the work area to check.<br>

**cAlias**<br>
Character expression indicating the alias of the table to check.<br><br>

### Example

	* Demonstrate ISRLOCKED()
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


### Return Value
Logical<br><br>

 
### Note
If nRecord is 0, or if there are no parameters, then it returns the lock status for the current record.<br>

A record lock remains until an UNLOCK is given against it, the table is closed, or JAXBase terminates.<br><br>

### See Also
[[RLOCK()]] Function<br>
[[FLOCK()]] Function<br>
[[ISFLOCKED()]] Function<br>
