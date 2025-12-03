TEXTMERGE(cExpression [, lRecurse [, cLeftDelimiter [, cRightDelimiter]]])<br>

### Remarks
Evaluate an expression for text merge parameters.<br><br>

### Parameters
**cExpression**<br>
Expression to evaluate.<br>

**lRecurse**<br>
If true (.T.), recurses through the various layers of the textmerge until no delimiters remain.<br>

**cLeftDelimiter**<br>
Character indicating an override of the left delimiter.<br>

**cRightDelimiter**<br>
Character indicating an override of the right delimiter.<br>



### Example

	* Demonstrate TEXTMERGE
	CLEAR ALL
	CLOSE ALL
	SET EXCLUSIVE ON
	SET CONSOLE ON
	ACTIVATE CONSOLE
	CLEAR
	
	TxtMrg="Tesing the <<test2>>"
	test2="recursing <<test3>>"
	test3="feature"
	
	? TEXTMERGE(TxtMrg)


### Return Value
Character<br>


### Note
cLeftDelimiter and cRightDelimiter will temporarily override the text merge delimiters already set in the system.<br>

If the cExpression was created in a TEXT/ENDTEXT block, any settings from that block will be respected.<br><br>


### See Also
[[EVALUATE()]] Function<br>
[[SET DELIMITERS]] Command<br>
[[SET TEXTMERGE]] Command<br>
[[TEXT/ENDTEXT]] Command<br>
