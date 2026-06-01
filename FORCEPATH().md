FORCEPATH(cFileName, cPath)<br>


### Remarks
Returns a string where the original file path is replaced with the specified file path.<br>

### Parameters
**cFileName**
String containing a file name.<br>

**cPath**<br>
String containing the new path.<br><br>

### Example

	* Demonstrate FORCEPATH()
	CLEAR ALL
	CLOSE ALL
	SET CONSOLE ON
	ACTIVATE CONSOLE
	CLEAR
	SET NAMING TO LOWER
	? FORCEPATH("counties.dbf","C:\DATA")	&& Returns c:\data\counties.dbf
	? FORCEPATH("","C:\DATA")				&& Returns c:\data\
	? FORCEPATH("C:\TEST.TXT","C:\DATA")	&& Returns c:\data\counties.dbf
	? FORCEPATH("C:\TEST","C:\DATA")		&& Returns c:\data\test
	? FORCEPATH("C:\TEST\","C:\DATA")		&& Returns c:\data\


### Return Value
Character<br><br>

### Note
What FORCEPATH() returns is dictated by the SET NAMING command.  Further, FORCEPATH() does not do any checking.  It assumes that it is being given a legal Path and File information.<br><br>

### See Also
[[ADDBS()]] Function<br>
[[DEFAULTEXT()]] Function<br>
[[FILE()]] Function<br>
[[FORCEPATH()]] Function<br>
[[JUSTDRIVE()]] Function<br>
[[JUSTEXT()]] Function<br>
[[JUSTFNAME()]] Function<br>
[[JUSTFULLPATH()]] Function<br>
[[JUSTPATH()]] Function<br>
[[JUSTSTEM()]] Function<br>
[[SET NAMING]] Command<br>

Functions [[F through L]]<br>
