CURREC([nRecNo [, nWorkArea | cAlias]])

### Remarks
Gets the current record directly from the table or cursor.<br>

### Parameters
**nRecNo**
Record to retrieve from the table or cursor<br>

**nWorkArea | cAlias**<br>
Numeric work area literal or character literal for alias name of table to use.<br>

### Example

	* Demonstrate CURVAL()
	CLEAR ALL
	CLOSE ALL
	SET CONSOLE ON
	ACTIVATE CONSOLE
	CLEAR
	
	USE (_JAXFolder+"data\counties")
	GOTO TOP
	? CURREC(10)

<br>

### See Also
[[CURVAL()]] Function<br>
