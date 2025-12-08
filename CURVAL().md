CURVAL(cField [, nWorkAreak | cAlias])<br>


### Remarks
Returns a field value directly from the current record in a JAXBase table.<br><br>

### Parameters
**cField**<br>
Numeric expression of the record to fetch.  A record number of 0 indicates the current record.<br>

**nWorkArea | cAlias**<br>
Numeric expression or character expression that indicates which work area or alias to use.<br><br>

### Example

	* Demonstrate CURVAL()
	CLEAR ALL
	CLOSE ALL
	SET CONSOLE ON
	ACTIVATE CONSOLE
	CLEAR
	
	USE (_JAXFolder+"data\counties")
	GOTO TOP
	? CURVAL("name")


### Return Value
JAXBase Record Object<br><br>


### See Also
[[CURREC()]] Function<br>
