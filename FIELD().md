FIELD(nFieldNumber [,WorkArea | cAlias])<br>


### Remarks
Returns the specified field name.<br><br>

### Parameters
**nFieldNumber**<br>
A numeric expression indicating which field name from the field list to return.<br>

**nWorkArea**<br>
Numeric expression indicating the work area to check.<br>

**cTableAlias**<br>
Character expression indicating the alias of the table to check.<br>

### Example

	* Demonstrate FIELD()
	CLEAR ALL
	CLOSE ALL
	SET EXCLUSIVE ON
	SET CONSOLE ON
	ACTIVATE CONSOLE
	CLEAR
	
	USE (_JAXFolder+"data\counties")
	? FIELD(1)
	? FIELD(2)


### Return Value
Character<br><br>

### Note
If there is no table open in the work area, an error is generated.<br><br>

### See Also
[[DISPLAY STRUCTURE]] Command<br>
[[FCOUNT()]] Function<br>
[[FSIZE()]] Function<br>

[[A through E]]<br>
[[F through L]]<br>
[[M through Y]]
