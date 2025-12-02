JUSTFULLPATH(cExpession)<br>


### Remarks
Returns the path of the file name expression ending with a backslash.<br><br>

### Parameters
**cExpression**<br>
Character expression with drive-path-file information.<br><br>

### Example

	* Demonstrate JUSTFULLPATH()
	CLEAR ALL
	CLOSE ALL
	SET EXCLUSIVE ON
	SET CONSOLE ON
	ACTIVATE CONSOLE
	CLEAR
	
	SET NAMING TO LOWER
	? JUSTFULLPATH ("FILE.TXT")			&& Returns ""
	? JUSTFULLPATH ("c:\TEMP.TEST\")			&& Returns "c:\temp.test\"
	? JUSTFULLPATH ("c:\TEMP.TEST\Test.jpg")	&& Returns "c:\temp.test\"


### Return Value
Character<br><br>

### Note
File name validation is not performed.  JUSTFULLPATH simply strips a path from the expression and returns it.  If none is found, an empty string is returned.<br>

SET NAMING TO affects JUSTFULLPATH.<br><br>

### See Also
[[JUSTDRIVE()]] Function<br>
[[JUSTEXT()]] Function<br>
[[JUSTFNAME()]] Function<br>
[[JUSTPATH()]] Function<br>
[[JUSTSTEM()]] Function<br>
[[SET NAMING]] Command
