JUSTPATH(cExpression)<br>


### Remarks
Returns the path of the file name expression.<br><br>

### Parameters
**cExpression**<br>
Character expression with drive-path-file information.<br><br>

### Example

	* Demonstrate JUSTPATH()
	CLEAR ALL
	CLOSE ALL
	SET CONSOLE ON
	ACTIVATE CONSOLE
	CLEAR
	
	SET NAMING TO LOWER
	? JUSTPATH("FILE.TXT")			&& Returns ""
	? JUSTPATH ("c:\TEMP.TEST\")			&& Returns "c:\temp.test"
	? JUSTPATH ("c:\TEMP.TEST\Test.jpg")	&& Returns "c:\temp.test"


### Return Value
Character<br><br>

### Note
File name validation is not performed.  JUSTPATH simply strips a path from the expression and returns it.  If none is found, an empty string is returned.<br>

SET NAMING TO affects JUSTPATH().<br><br>

### See Also
[[JUSTDRIVE()]] Function<br>
[[JUSTEXT()]] Function<br>
[[JUSTFNAME()]] Function<br>
[[JUSTFULLPATH()]] Function<br>
[[JUSTSTEM()]] Function<br>
[[SET NAMING]] Command
