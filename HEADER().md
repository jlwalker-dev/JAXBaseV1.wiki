HEADER([nWorkArea | cAlias])<br>

### Remarks
Returns the HEADER class representing the header of the specified table or cursor.<br><br>

### Parameters
**nWorkArea**<br>
Numeric expression indicating the work area to check.<br>

**cTableAlias**<br>
Character expression indicating the alias of the table to check.<br>

### Example

	* Demonstrate HEADER()
	CLEAR ALL
	CLOSE ALL
	SET EXCLUSIVE ON
	SET CONSOLE ON
	ACTIVATE CONSOLE
	CLEAR
	
	USE (JAXFolder+"data\counties.dbf")
	? HEADER()


### Return Value
Numeric<br><br>

### Note
If no parameter is given, the current work area is assumed.  If an alias is provided and it is not found, an error is generated.<br>

Altering the header object will not alter the underlying table as it is simply a copy of the table's header.<br><br>

### See Also
[[USE]] Command<br>
[[HEADER]] Class<br>
[[CREATE CURSOR/TABLE]] Command<br>
