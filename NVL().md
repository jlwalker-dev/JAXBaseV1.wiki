NVL(eExpression1, eExpression2)<br>


### Remarks
Returns a non-null value from two expressions.<br><br>

### Parameters
**eExpression1, eExpression2**<br>
NVL() returns eExpression2 if eExpression1 is null, otherwise returns eExpression1.<br><br>

### Example

	* Demonstrate NVL()
	CLEAR ALL
	CLOSE ALL
	SET CONSOLE ON
	ACTIVATE CONSOLE
	CLEAR
	
	mNul=.NULL.
	? NVL(mNul,"Not Null")


### Return Value
JAXBase data type or object<br>

### Note
Use the NVL() function to prevent NULL values from being used where it is not supported or not relevant.<br><br>

### See Also
[[ISNULL()]] Function<br>
[[SET NULL]] Command<br>
