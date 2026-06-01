FOUND([nWorkArea, cAlias])<br>


### Remarks
Returns a value of true (.T.) if the last LOCATE command, SEEK command, or SEEK() function successfully found an exact matching record.<br><br>

### Parameters
**nWorkArea**<br>
Numeric expression indicating the work area to check.<br>

**cTableAlias**
Character expression indicating the alias of the table to check.<br><br>

### Example

	* Demonstrate FOUND()
	CLEAR ALL
	CLOSE ALL
	SET EXCLUSIVE ON
	SET CONSOLE ON
	ACTIVATE CONSOLE
	CLEAR
	USE (_JAXFolder+"data\counties")
	SET INDEX TO COUNTIES_BYSTATE
	LOCATE FOR STATE="FL"
	? FOUND()
	SEEK "CAVENTURA"
	? FOUND()


### Return Value
Logical<br><br>

### Note
Returns a value of true (.T.) if the most recent FIND, LOCATE, SEEK or CONTINUE command was successful.  FOUND() is also affected by the SEEK() function.<br>

If there is no table open in the work area you specify, FOUND() returns false (.F.).  If you specify an alias and it does not exist, an error is generated.<br>

### See Also
[[CONTINUE]] Command<br>
[[LOCATE]] Command<br>
[[SEEK]] Command<br>
[[SEEK()]] Function<br>
[[EOF()]] Function<br>

Functions [[F through L]]<br>
