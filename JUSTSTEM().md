JUSTSTEM(cExpression)<br>


### Remarks
Returns the stem portion of a file name (filename minus extension).<br><br>

### Parameters
**cExpression**<br>
Character expression with drive-path-file information.<br><br>

### Example

	* Demonstrate JUSTSTEM()
	CLEAR ALL
	CLOSE ALL
	SET CONSOLE ON
	ACTIVATE CONSOLE
	CLEAR
	
	SET NAMING TO LOWER
	? JUSTSTEM("FILE.TXT")			&& Returns "file"
	? JUSTSTEM ("c:\TEMP.TEST\")		&& Returns ""
	? JUSTSTEM ("c:\TEMP.TEST\Test.jpg")	&& Returns "test"


### Return Value
Character<br><br>

### Note
File name validation is not performed.  JUSTSTEM simply strips a file name from the expression, strips the extension from the file name and returns it.  If none is found, an empty string is returned.<br>

SET NAMING TO affects JUSTSTEM().<br><br>

### See Also
[[JUSTDRIVE()]] Function<br>
[[JUSTEXT()]] Function<br>
[[JUSTFNAME()]] Function<br>
[[JUSTFULLPATH()]] Function<br>
[[JUSTPATH()]] Function<br>
[[SET NAMING]] Command<br>
