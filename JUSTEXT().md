JUSTEXT(cExpression)<br>


### Remarks
Returns the extension from a file name in a character expression.<br><br>

### Parameters
**cExpression**<br>
Character expression with drive-path-file information.<br><br>

### Example

	* Demonstrate JUSTEXT()
	CLEAR ALL
	CLOSE ALL
	SET CONSOLE ON
	ACTIVATE CONSOLE
	CLEAR
	
	SET NAMING TO LOWER
	? JUSTEXT("FILE.TXT")			&& Returns "txt"
	? JUSTEXT("MyObj.property)			&& Returns "property"
	? JUSTEXT("c:\TEMP.TEST\Test.jpg")	&& Returns "jpg"


### Return Value
Character<br><br>

### Note
File name validation is not performed.  JUSTEXT simply strips a file name from the expression and returns anything after the last period.  If none is found, an empty string is returned.<br>

SET NAME TO affects JUSTEXT().  <br><br>

### See Also
[[JUSTDRIVE()]] Function<br>
[[JUSTFNAME()]] Function<br>
[[JUSTFULLPATH()]] Function<br>
[[JUSTPATH()]] Function<br>
[[JUSTSTEM()]] Function<br>
[[SET NAMING]] Command
