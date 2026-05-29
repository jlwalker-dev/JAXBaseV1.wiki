FULLPATH(cFileName [,lSearch])<br>


### Remarks
Returns a string representing a file with an absolute path.<br>

<br><br>

### Parameters
**cFileName**<br>
Character expression holding a file or partial path and file name.<br><br>

**lSearch**  Slated for Version 1.0<br>
If true (.T.), all subfolders will be searched in the default and path list folders.<br>

<br><br>

Example

	* Demonstrate  FULLPATH() assuming that
	* the C:\TEMP folder exists
	CLEAR ALL
	CLOSE ALL
	SET CONSOLE ON
	SET NAMING TO LOWER
	ACTIVATE CONSOLE
	CLEAR

	SET PATH TO (_JAXTEMP)
	=STRTOFILE("test",_JAXTEMP+"\TEST.txt")
	? FULLPATH("test.txt")		&& Returns the value of _JAXTEMP

<br><br>

### Return Value
Character<br><br>

<br><br>

### Note
FULLPATH() uses the current default path and path list when searching for the file and returns the file name with the absolute path, making it easier to address a file or pass a file with path to another module or program.<br>

FULLPATH() is affected by the SET NAMING command.<br>

If cFileName is not found in the default path, FULLPATH() will search the path list, and if found, return the file with an absolute path.  If it is not found, the file is appended to the default path.<br>

When searching for a file, use FILE() to make sure the resulting path and file exists.<br>

<br><br>

### See Also
[[DBF()]] Function<br>
[[FILE()]] Function<br>
[[GETFILE()]] Function<br>
[[LOCFILE()]] Function<br>
[[SET NAMING]] Command<br>
