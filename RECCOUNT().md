RECCOUNT([nWorkArea | cAlias])<br>


### Remarks
Returns the number of records in the specified table.<br><br>

### Parameters
**nWorkArea**<br>
Numeric expression indicating the work area to check.<br>

**cTableAlias**<br>
Character expression indicating the alias of the table to check.<br>

### Example

	* Demonstrate RECCOUNT()
	CLEAR ALL
	CLOSE ALL
	SET CONSOLE ON
	ACTIVATE CONSOLE
	CLEAR
	
	USE (_JAXFolder+"data\counties")
	? RECCOUNT()


### Return Value
Numeric<br><br>

### Note
If no parameter is provided, the current work area is used.  If an alias is provided and not found, an error is generated.<br><br>

### See Also
[[FSIZE()]] Function<br>
[[HEADER()]] Function<br>
[[RECNO()]] Function<br>
[[RECSIZE()]] Function<br>
