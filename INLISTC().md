INLISTC(cExpression1, cExpression2 [, cExpression3 ..])<br>


### Remarks
Indicates if an expression matches an element of a set of character expressions using a case-insensitive search.<br><br>

### Parameters
**cExpression1**<br>
Expression to test.<br>

**cExpression2 [,cExpresion3…]**<br>
List of character expressions to test against.<br><br>

### Example

	* Demonstrate INLISTC()
	CLEAR ALL
	CLOSE ALL
	SET CONSOLE ON
	ACTIVATE CONSOLE
	CLEAR
	
	? INLISTC("C","a","b","c","d","e")


### Return Value
Logical<br><br>

### Note
Returns true (.T.) if the first expression matches one of the list of character elements using a case-insensitive match.<br>

All expressions must be character strings.<br>

If the null (.NULL.) value is one of the entries, the expression returns the null (.NULL.) value<br><br>

### See Also
[[$]] Operator<br>
[[BETWEEN()]] Function<br>
[[AT()]] Function<br>
[[ATLINE()]] Function<br>
[[INLIST()]] Function<br>
[[OCCURS()]] Function<br>
[[RAT()]] Function<br>
[[RATLINE()]] Function<br>
