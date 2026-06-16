FCOUNT(nWOrkArea | cAlias)<br>


### Remarks
Returns the number of fields in the specified table or cursor.<br><br>

### Parameters
**nWorkArea**<br>
Numeric expression indicating the work area to check.<br>

**cTableAlias**<br>
Character expression indicating the alias of the table to check.<br>

Example

	* Demonstrate FCOUNT()
	CLEAR ALL
	CLOSE ALL
	SET EXCLUSIVE ON
	SET CONSOLE ON
	ACTIVATE CONSOLE
	CLEAR
	
	USE (_JAXFolder+"data\counties")
	? FCOUNT()


### Return Value
Numeric<br><br>

### Note
If you do not give it parameters, FCOUNT() uses the current work area.  If a work area number was specified, or no parameter give, and a table is not open then FCOUNT() will return 0.  If an alias is provided and does not exist, FCOUNT() will generate an error.<br><br>

### See Also
[[DBF()]] Function<br>
[[FIELD()]] Function<br>
[[FSIZE()]] Function<br>

[[A through E]]<br>
[[F through L]]<br>
[[M through Y]]

