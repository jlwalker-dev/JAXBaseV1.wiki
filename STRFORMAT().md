STRFORMAT(cExpression [, eExpression1 [, eExpression2 ...]])<br>


### Remarks
Merges values into a string formatted use position codes.<br><br>

### Parameters
**cExpression**<br>
Character expression containing codes that indicate where to merge the eExpressions into the string.<br>

**eExpression1, eExpression2 …**<br>
Expressions that will be merged into cExpression.<br><br>

### Example

	* Demonstrate STRFORMAT()
	CLEAR ALL
	CLOSE ALL
	SET CONSOLE ON
	ACTIVATE CONSOLE
	CLEAR
	
	* The following returns "Dear John, you own me $12.43"
	? STRFORMAT("Dear {0}, you owe me {1}","John",12.43)
	
	? STRFORMAT("{0}",523.99437)	&& Returns "523.99"
	
	* Returns "one for the money and 2 for the show"
	? STRFORMAT("{0} for the money and {1} for the show","one",2)
	
	? STRFORMAT("{0} + {0} = {1}",1,2)	&& Returns "1 + 1 = 2"

### Return Value
Character<br><br>

### Note
STRFORMAT() uses codes similar to other popular languages where each {code} token accepts a value from the eExpression list.  If there are 7 {code} tokens in the string, 7 eExpressions are expected.  If there are not enough, the remaining code positions will be filled in with a blank value.  If there are too many expressions, the extras will be lost.<br>

When processing a numeric value, if the value is a whole number (1.00, 2, etc), then the number is displayed without any decimal precision.  Otherwise the current SET DECIMALS value is use.<br><br>

### See Also
[[SET DECIMALS]] Command<br>
[[STR()]] Function<br>
[[TOSTRING()]] Function<br>
[[TRANSFORM()]] Function<br>
