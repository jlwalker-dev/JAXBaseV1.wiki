FULLPATH(cFileName [,lSearch])<br>


### Remarks
Returns a string representing an absolute path for the provided file.<br>

<br>

### Parameters
**cFileName**<br>
Character expression holding a file or partial path and file name.<br><br>

**lSearch**  Slated for Version 1.0<br>
If true (.T.), all subfolders will be searched in the default and path list folders.<br>

<br>

### Example

	* Demonstrate  FULLPATH() assuming that
	* the C:\TEMP folder exists
	CLEAR ALL
	CLOSE ALL
	SET CONSOLE ON
	SET NAMING TO LOWER
	ACTIVATE CONSOLE
	CLEAR

	SET PATH TO (_JAX.TempFolder),(_JAX.WorkFolder)
	=STRTOFILE("test",_JAX.TempFolder+"TEST.txt")
	? FULLPATH("test.txt")		&& Returns the value of _JAX.TempFolder

<br>

### Return Value
Character<br><br>

<br>

### Note
FULLPATH() uses the current default path and path list when searching for the file and returns the file name with the absolute path, making it easier to address a file or pass a file with path to another module or program.<br>

FULLPATH() is affected by the SET NAMING command.<br>

If cFileName is not found in the default path, FULLPATH() will search the path list, and if found, return the file with an absolute path.  If it is not found, the file is appended to the default path.<br>

If a full or relative path is provided with the file name (e.g. "..\Test\test.txt") then the default path is used to determine if the provided path information is correct and if the file is found, the full path is returned.<br>

When searching for a file, use FILE() to make sure the resulting path and file exists.<br>

If the search is unsuccessful, an empty string is returned.<br>

<br>

### See Also
[[DBF()]] Function<br>
[[FILE()]] Function<br>
[[GETFILE()]] Function<br>
[[LOCFILE()]] Function<br>
[[SET NAMING]] Command<br>
