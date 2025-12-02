ISEXCLUSIVE([nWorkArea | cAlias])<br>


### Remarks
Returns a logical true (.T.) if the table is opened in exclusive mode.<br>

### Parameters
**nWorkArea**<br>
Numeric expression indicating the work area to check.<br>

**cTableAlias**<br>
Character expression indicating the alias of the table to check.<br><br>

### Example

	* Demonstrate ISEXCLUSIVE()
	CLEAR ALL
	CLOSE ALL
	SET EXCLUSIVE OFF
	SET CONSOLE ON
	ACTIVATE CONSOLE
	CLEAR

	USE (_JAXFolder+"data\counties") EXLUSIVE
	? ISEXCLUSIVE()


### Return Value
Logical<br>

### Note
A table must be opened using the EXCLUSIVE keyword or while SET EXCLUSIVE is set ON.<br>

Cursors, by their nature, are always opened in EXCLUSIVE mode and ISEXCLUSIVE() will always return a true (.T.) for a cursor.<br><br>

### See Also
[[SET EXCLUSIVE]] Command<br>
[[USE]] Command<br>
