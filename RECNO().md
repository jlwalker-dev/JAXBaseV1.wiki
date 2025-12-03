RECNO([nWorkArea | cAlias])<br>


### Remarks
Returns the physical record under the current record pointer.<br><br>

### Parameters
**nWorkArea**<br>
Numeric expression indicating the work area to check.<br>

**cTableAlias**<br>
Character expression indicating the alias of the table to check.<br><br>

### Example

	* Demonstrate RECNO()
	CLEAR ALL
	CLOSE ALL
	SET CONSOLE ON
	ACTIVATE CONSOLE
	CLEAR
	
	USE (_JAXFolder+"data\counties")
	LOCATE FOR STATE="MN"
	? RECNO()


### Return Value
Numeric<br><br>

### Note
If no parameter is provided, the current work area is used.  If an alias is provided and not found, an error is generated.<br><br>

### See Also
[[FSIZE()]] Function<br>
[[HEADER()]] Function<br>
[[RECCOUNT()]] Function<br>
[[RECSIZE()]] Function<br>
