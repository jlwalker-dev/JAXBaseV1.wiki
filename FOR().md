FOR(nIndexNumber [, nWorkArea | cAlias])<br>


### Remarks
Returns the FOR filter expression for the specified index.<br><br>

### Parameters
**nIndexNumber**<br>
Numeric expression indicating which index to interrogate from the index list.<br>

**nWorkArea**<br>
Numeric expression indicating the work area to check.<br>

**cTableAlias**<br>
Character expression indicating the alias of the table to check.<br><br>

### Example

	* Demonstrate FOR()
	CLEAR ALL
	CLOSE ALL
	SET EXCLUSIVE ON
	SET CONSOLE ON
	ACTIVATE CONSOLE
	CLEAR
	
	USE (_JAXFolder+"data\counties.dbf")
	SET INDEX TO COUNTIES_STATE
	SET INDEX TO COUNTIES_NAME
	
	? FOR(2)

### Return Value
Charcter<br><br>

### Note
If the second parameter is not provided, the current work area is use.<br>

If an alias is given and not found, an error is generated.<br>

If there is no index open or the nIndexNumber goes beyond the limits of the index list, and empty character value is returned.<br>

### See Also
[[INDEX]] Command<br>

Functions [[F through L]]<br>
