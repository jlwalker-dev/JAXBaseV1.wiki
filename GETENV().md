GETENV(cVariableName)


Status
Slated for Version 0.6

Remarks
Returns the specified operating system environment variable as a string.

Parameters
cVariableName
Character expression specifying the environment variable's value to return.

Example
* Demonstrate GETENV()
CLEAR ALL
CLOSE ALL
SET EXCLUSIVE ON
SET CONSOLE ON
ACTIVATE CONSOLE
CLEAR

* JAXBase converts common environment 
* variables between Windows and Linux.
? GETENV("$HOME")
? GETENV("%USERPROFILE%")


Return Value
Character

Note
JAXBase converts common Windows and Linux environment variables.

Windows | Linux | Description
-- | -- | --
%USERPROFILE% | $HOME | User's home path
%TEMP% | $TEMP or /tmp | Operating system's temporary folder
PATH | PATH | Operating path list

See Also
DISKSPACE() Function
OS() Fuction
VERSION() Function
