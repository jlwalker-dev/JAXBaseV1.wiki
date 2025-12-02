FULLPATH(cFileName)<br>


### Remarks
Returns a string representing a file with an absolute path.<br><br>

### Parameters
**cFileName**<br>
Character expression holding a file or partial path and file name.<br><br>

Example

	* Demonstrate  FULLPATH() assuming that
	* the C:\TEMP folder exists
	CLEAR ALL
	CLOSE ALL
	SET CONSOLE ON
	SET NAMING TO LOWER
	ACTIVATE CONSOLE
	CLEAR
	
	SET DEFAULT TO (_JAXTemp)
	=STRTOFILE("test","TEST.txt")
	? FULLPATH("test.txt")		&& Returns c:\temp\test.txt

### Return Value
Character<br><br>

### Note
FULLPATH() returns the file name with the absolute path, making it easier to address a file or pass a file with path to another module or program.<br>

FULLPATH() is affected by the SET NAMING command.<br>

If cFileName is not found, FULLPATH() will search the path list, and if found, return the file with an absolute path.  If it is not found, an empty character string is returned.<br><br>

### See Also
[[DBF()]] Function<br>
[[FILE()]] Function<br>
[[GETFILE()]] Function<br>
[[LOCFILE()]] Function<br>
[[SET NAMING]] Command<br>
