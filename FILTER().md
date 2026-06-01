FILTER(nWorkArea | cAlias)<br>

### Remarks
Returns the current filter to the specified work area or alias.<br><br>

### Parameters
**nWorkArea**<br>
Numeric expression indicating the work area to check.<br>

**cTableAlias**<br>
Character expression indicating the alias of the table to check.<br><br>

### Example

	* Demonstrate FILTER()
	CLEAR ALL
	CLOSE ALL
	SET EXCLUSIVE ON
	SET CONSOLE ON
	ACTIVATE CONSOLE
	CLEAR
	
	USE (_JAXFolder+"data\counties.dbf")
	SET FILTER TO State="WI"
	? FILTER()
	COUNT TO A
	? RECCOUNT(), A


### Return Value
Character<br><br>

### Note
If an alias is given and it does not exist, an error is generated.  If a work area is given or the parameter omitted, and there is no open table, then an empty character string is returned.<br><br>

### See Also
[[SET FILTER]] Command<br>

Functions [[F through L]]<br>
