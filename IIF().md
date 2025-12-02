IIF(lCondition, eExpression1, eExpression2)<br>


### Remarks
Returns one of two expressions based on the provided condition.<br>

### Parameters
**lCondition**<br>
Logical condition expression.<br>

**eExpression1**<br>
Expression to return if lCondition is true (.T.)<br>

**eExpression2**
Expression to return if lCondition is false (.F.)<br><br>


### Example

	* Demonstrate IIF()
	CLEAR ALL
	CLOSE ALL
	SET CONSOLE ON
	ACTIVATE CONSOLE
	CLEAR
	
	IIF(HOUR(SECONDS())<12,"AM","PM")


### Return Value
JAXBase data type or object<br><br>

### Note
Also known as an immediate IF, can replace simple IF / ENDIF statements and is especially useful in report and label expressions to conditionally specify field contents.<br><br>

### See Also
[[ICASE()]] Function<br>
[[IF/ELSEIF/ELSE/ENDIF]] Command<br>
