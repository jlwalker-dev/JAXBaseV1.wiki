NDX(nIndex [,nWorkArea | cAlias])<br>


### Remarks
Returns the name of the index at the indicated position in the current or specified work area or alias.<br><br>

### Parameters
**nIndex**<br>
Numeric expression indicating what index name to return from the index list.<br>

**nWorkArea**<br>
Numeric expression that indicates which work area to use.<br>

**cAlias**<br>
Character expression that indicates which alias to use.<br>

### Example

	* Demonstrate NDX()
	CLEAR ALL
	CLOSE ALL
	SET EXCLUSIVE ON
	SET CONSOLE ON
	ACTIVATE CONSOLE
	CLEAR
	
	USE (_JAXFolder+"data\counties")
	SET INDEX TO Counties_ByState
	? NDX(1)

### Return Value
Character<br><br>

 
### Note
If nIndex does not match an index entry, an empty character value is returned.<br>

If nIndex references a structural index (Slated for Version 2.0) then the name is returned in the format CDXNameStem + pipe character "|" + IndexName.  If it is an IDX file, just the file name stem of the IDX file is returned.<br><br>

### See Also
[[INDEX]] Command<br>
[[KEY()]] Function<br>
[[SET INDEX]] Command<br>
[[USE]] Command<br>
