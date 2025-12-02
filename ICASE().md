ICASE(lCondition1, eResult1 [, lCondition2, eResult2]..., eOtherwiseResult)<br>


### Remarks
Evaluates the result from a list of conditions.<br><br>

### Parameters
**lCondition**
Expression that evaluates to a logical true (.T.) or false (.F.)<br>

**eResult**
An expression that is a valid JAXBase data type or object.<br>

**eOtherwiseResult**
An expression that is a valid JAXBase data type or object.<br><br>

### Example

	* Demonstrate ICASE()
	CLEAR ALL
	CLOSE ALL
	SET CONSOLE ON
	ACTIVATE CONSOLE
	CLEAR
	
	? "Good "+ICASE(HOURS(SECONDS())<12,"morning!", HOURS(SECONDS())<18, "afternoon!", "Evening!")


### Return Value
A valid JAXBase data type or object.<br><br>

### Note
ICASE() returns the eResult after the first lCondition that evaluates to true (.T.) or the eOtherwiseResult.<br>

You can pass up to 100 pairs of parameters for ICASE().<br><br>

### See Also
[[IIF()]] Function<br>
[[EVALUATE()]] Function<br>
[[EVL()]] Function<br>
