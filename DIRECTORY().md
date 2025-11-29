DIRECTORY(cDirectoryName [,nFlags])


Status
Slated for Version 0.6

Remarks
Locates the specified directory.

Parameters
cDirectoryName
Character expression that specifies the name of the directory to check.

nFlags
Numeric expression where:
•	0 (default if omitted) returns false (.F.) if the directory exists but is Hidden or a System folder
•	1 causes DIRECTORY() to return true (.T.) if the directory exists regardless of its attributes

Example
* Demonstrate 
CLEAR ALL
CLOSE ALL
SET NAMING TO NATURAL
SET EXCLUSIVE ON
SET CONSOLE ON
ACTIVATE CONSOLE
CLEAR

IF "WINDOWS" $ OS
? DIRECTORY("C:\WINDOWS") 	&& Returns .T. in Windows
ELSE
	? DIRECTORY("/root")	&& Returns .T. in Linux
ENDIF


Return Value
Logical
