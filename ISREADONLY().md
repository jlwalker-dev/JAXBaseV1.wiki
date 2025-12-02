ISREADONLY([nWorkArea, cAlias])<br>


### Remarks
Returns a logical value to indicate if the table is read only.<br><br>

### Parameters
**nWorkArea**<br>
Numeric expression indicating the work area to check.<br>

**cAlias**<br>
Character expression indicating the alias of the table to check.<br><br>

### Example

	* Demonstrate ISREADONLY()
	CLEAR ALL
	CLOSE ALL
	SET EXCLUSIVE ON
	SET CONSOLE ON
	ACTIVATE CONSOLE
	CLEAR
	
	USE (_JAXFolder+"data\counties") READONLY
	? ISREADONLY()
	

### Return Value
Logical<br><br>

### Note
A table or cursor must be opened or created with the READONLY keyword.<br><br>

### See Also
[[ISEXCLUSIVE()]] Function<br>
[[SELECT]] Command<br>
[[USE]] Command<br>
