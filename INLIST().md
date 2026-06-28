INLIST(eExpression1, eExpression2 [, eExpression3 ..])<br>


### Remarks
Indicates if an expression matches an of a set of expressions.<br><br>

### Parameters
**eExpression1**<br>
Expression to test.<br>

**eExpression2 [,eExpresion3…]**<br>
List of expressions to test against.<br><br>

### Example

	* Demonstrate INLIST()
	CLEAR ALL
	CLOSE ALL
	SET CONSOLE ON
	ACTIVATE CONSOLE
	CLEAR
	
	? INLIST("C","A","B","C","D","E")
	? INLIST("c","A","B","C","D","E")


### Return Value
Logical<br><br>

### Note
Returns true (.T.) if the first expression matches one of included list elements.<br>

All expressions must be of the same type (Character, Numeric, Logical, Date or DateTime).<br>

Date and DateTime values are stored the same in JAXBase, but the Date values have their time set at midnight (00:00:00), so they can appear together in the INLIST() function.<br>

If the null (.NULL.) value is one of the entries, the expression returns the null (.NULL.) value<br><br>

### See Also
[[$]] Operator<br>
[[BETWEEN()]] Function<br>
[[AT()]] Function<br>
[[ATLINE()]] Function<br>
[[INLISTC()]] Function<br>
[[OCCURS()]] Function<br>
[[RAT()]] Function<br>
[[RATLINE()]] Function<br>
