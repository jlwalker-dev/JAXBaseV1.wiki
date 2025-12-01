DIRECTORY(cDirectoryName [,nFlags])<br>


### Remarks
Locates the specified directory.<br>

### Parameters
**cDirectoryName**<br>
Character expression that specifies the name of the directory to check.<br>

**nFlags**<br>
Numeric expression where:<br>
•	0 (default if omitted) returns false (.F.) if the directory exists but is Hidden or a System folder<br>
•	1 causes DIRECTORY() to return true (.T.) if the directory exists, regardless of its attributes<br>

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


### Return Value
Logical<br>



