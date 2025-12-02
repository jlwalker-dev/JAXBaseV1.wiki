GETENV(cVariableName)<br>


### Remarks
Returns the specified operating system environment variable as a string.<br><br>

### Parameters
**cVariableName**<br>
Character expression specifying the environment variable's value to return.<br>

### Example

	* Demonstrate GETENV()
	CLEAR ALL
	CLOSE ALL
	SET CONSOLE ON
	ACTIVATE CONSOLE
	CLEAR
	
	* JAXBase converts common environment 
	* variables between Windows and Linux.
	? GETENV("$HOME")
	? GETENV("%USERPROFILE%")


### Return Value
Character<br><br>

### Note
JAXBase converts common Windows and Linux environment variables.<br>

Windows | Linux | Description
-- | -- | --
%USERPROFILE% | $HOME | User's home path
%TEMP% | $TEMP or /tmp | Operating system's temporary folder
PATH | PATH | Operating path list

<br>

### See Also
[[DISKSPACE()]] Function<br>
[[OS()]] Fuction<br>
[[VERSION()]] Function<br>
