ISODD(nExpression)<br>

### Remarks
Returns a value of true (.T.) if the integer portion of a numeric expression is not divided evenly by 2.<br><br>

### Parameters
**nExpression**<br>
Numeric expression to check.<br><br>

### Example

	* Demonstrate ISODD()
	CLEAR ALL
	CLOSE ALL
	SET CONSOLE ON
	ACTIVATE CONSOLE
	CLEAR
	
	? ISODD(2.3)	&& Returns .T.
	? ISODD(201)	&& Returns .F.


### Return Value
Logical<br><br>

### Note
ISODD() checks the entire integer portion of the expression.<br><br>

### See Also
[[INT()]] Function<br>
[[ROUND()]] Function<br>
