ISFLOCKED([nWorkArea | cAlias])<br>


### Remarks
Returns a value of true (.T.) if the table header is locked, otherwise returns a value of false (.F.).<br><br>

### Parameters
**nWorkArea**<br>
Numeric expression indicating the work area to check.<br>

**cTableAlias**<br>
Character expression indicating the alias of the table to check.<br><br>

### Example

	* Demonstrate ISFLOCKED()
	CLEAR ALL
	CLOSE ALL
	SET EXCLUSIVE OFF
	SET CONSOLE ON
	ACTIVATE CONSOLE
	CLEAR

	USE (_JAXFolder+"data\counties") EXCLUSIVE
	? FLOCKED()	&& Returns .T.

	SELECT * FROM COUNTIES FOR STATE="WY" INTO CURSOR WYNOT
	? FLOCKED("WYNOT")	&& Cursor returns .T.


### Return Value
Logical<br><br>

### Note
Tables opened with the EXCLUSIVE keyword, while EXCLUSIVE is set ON, all cursors, or a table with a lock on the header will all return a value of true (.T.) .<br>

If the alias is not found, an error is generated.<br><br>

### See Also
[[FLOCK()]] Function<br>
[[ISRLOCKED()]] Function<br>
[[LOCK()]] Function<br>
[[RLOCK()]] Function<br>
[[SELECT SQL]] Command<br>
[[USE]] Command<br>
