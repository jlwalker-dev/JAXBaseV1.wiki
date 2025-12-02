JUSTFNAME(cExpression)]] Function<br>


### Remarks
Returns the file stem and extension in the format _fname.ext_<br>

### Parameters
**cExpression**<br>
Character expression with drive-path-file information.<br><br>

### Example

	* Demonstrate JUSTFNAME()
	CLEAR ALL
	CLOSE ALL
	SET EXCLUSIVE ON
	SET CONSOLE ON
	ACTIVATE CONSOLE
	CLEAR
	
	SET NAMING TO LOWER
	? JUSTFNAME("FILE.TXT")			&& Returns "file.txt"
	? JUSTFNAME("MyObj.property)		&& Returns "myobj.property"
	? JUSTFNAME("c:\TEMP.TEST\Test.jpg")	&& Returns "test.jpg"


### Return Value
Character<br><br>

### Note
File name validation is not performed.  JUSTFNAME simply strips a file name from the expression and returns it.  If none is found, an empty string is returned.<br>

SET NAMING TO affects JUSTFNAME.<br><br>

### See Also
[[JUSTDRIVE()]] Function<br>
[[JUSTEXT()]] Function<br>
[[JUSTFULLPATH()]] Function<br>
[[JUSTPATH()]] Function<br>
[[JUSTSTEM()]] Function<br>
[[SET NAMING]] Command
