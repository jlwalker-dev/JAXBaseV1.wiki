INDEXSEEK(eExpression [, nWorkArea | cAlias [, nIndex | cIndexName [, nSession]])<br>


### Remarks
Performs a SEEK() function without moving the record pointer and returns the record number.<br><br>

### Parameters
**eExpression**<br>
Expression that holds the value to search for in the index.<br>

**nWorkArea**<br>
Numeric expression indicating the work area to check.  0 or negative indicates the current work area.<br>

**cAlias**<br>
Character expression indicating the alias of the table to check.<br>

**nIndex**
Index number from the open index list.  0 or negative means the current controlling index.<br>

**cIndexName**
Index name from the open index list.<br>

**nSession**<br>
Session ID of work area or alias.  0 or negative means the current data session.<br>

### Example

	* Demonstrate INDEXSEEK()
	CLEAR ALL
	CLOSE ALL
	SET EXCLUSIVE ON
	SET CONSOLE ON
	ACTIVATE CONSOLE
	CLEAR
	
	USE (_JAXFolder+"data\counties")
	GOTO TOP
	? RECNO(),state,county
	? INDEXSEEK("YORK",0,"counties_name")
	? RECNO(),state,county

 
### Return Value
Numeric<br><br>

### Notes
If a match is not found, -1 is returned.<br><br>

### See Also
[[SEEK]] Command<br>
[[SEEK()]] Function<br>
