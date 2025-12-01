FORCEPATH(cFileName, cPath)


Remarks
Returns a string where the original file path is replaced with the specified file path.

Parameters
cFileName
String containing a file name.

cPath
String containing the new path.

Example
* Demonstrate FORCEPATH()
CLEAR ALL
CLOSE ALL
SET EXCLUSIVE ON
SET CONSOLE ON
ACTIVATE CONSOLE
CLEAR
SET NAMING TO LOWER
? FORCEPATH("counties.dbf","C:\DATA")	&& Returns c:\data\counties.dbf
? FORCEPATH("","C:\DATA")			&& Returns c:\data\
? FORCEPATH("C:\TEST.TXT","C:\DATA")	&& Returns c:\data\counties.dbf
? FORCEPATH("C:\TEST","C:\DATA")		&& Returns c:\data\test
? FORCEPATH("C:\TEST\","C:\DATA")		&& Returns c:\data\

Return Value
Character

Note
What FORCEPATH() returns is dictated by the SET NAMING command.  Further, FORCEPATH() does not do any checking.  It assumes that it is being given a legal Path and File information.

See Also
ADDBS() Function
DEFAULTEXT() Function
FILE() Function
FORCEPATH() Function
JUSTDRIVE() Function
JUSTEXT() Function
JUSTFNAME() Function
JUSTFULLPATH() Function
JUSTPATH() Function
JUSTSTEM() Function
SET NAMING Command
