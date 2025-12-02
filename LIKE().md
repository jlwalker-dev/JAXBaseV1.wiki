LIKE(cExpression1, cExpression2)<br>


### Remarks
Returns true (.T.) if one character expression matches the other.<br><br>

### Parameters
**cExpression1**<br>
Compare this expression with cExpression2.  cExpression1 may contain wildcards * and ?.<br>

**cExpression2**<br>
The character expression to compare against.<br><br>

### Example

	* Demonstrate LIKE()
	CLEAR ALL
	CLOSE ALL
	SET CONSOLE ON
	ACTIVATE CONSOLE
	CLEAR
	
	? LIKE("abc*","abcdef")		&& Returns .T.
	? LIKE("abc*f","abcdef")	&& Returns .T.
	? LIKE("ab?def","abcdef")	&& Returns .T.
	? LIKE("ab?","abcdef")		&& Returns .F.


### Return Value
Logical<br><br>

 
### Note
LIKE() returns true (.T.) if cExpression1 matches cExpression2.<br>

Trailing blanks in cExpression1 are used in the comparison.<br>

The wildcard ? matches any single character, while * matches any number of characters.  You can mix wildcards together in any combination.<br><br>


### See Also
[[$]] Operator<br>
[[AT()]] Function<br>
[[ATC()]] Function<br>
[[OCCURS()]] Function<br>
[[RAT()]] Function<br>
[[LIKEC()]] Function<br>
