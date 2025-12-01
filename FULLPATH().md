FULLPATH(cFileName)


Status
Slated for Version 0.6

Remarks
Returns a string representing a file with an absolute path.

Parameters
cFileName
Character expression holding a file or partial path and file name.

Example
* Demonstrate  FULLPATH() assuming that
* the C:\TEMP folder exists
CLEAR ALL
CLOSE ALL
SET EXCLUSIVE ON
SET CONSOLE ON
SET NAMING TO LOWER
ACTIVATE CONSOLE
CLEAR

SET DEFAULT TO C:\TEMP
=STRTOFILE("test","TEST.txt")
? FULLPATH("test.txt")		&& Returns c:\temp\test.txt

Return Value
Character

Note
FULLPATH() returns the file name with the absolute path, making it easier to address a file or pass a file with path to another module or program.

FULLPATH() is affected by the SET NAMING command.

If cFileName is not found, FULLPATH() will search the path list, and if found, return the file with an absolute path.  If it is not found, an empty character string is returned.

See Also
DBF() Function
FILE() Function
GETFILE() Function
LOCFILE() Function
SET NAMING Command
