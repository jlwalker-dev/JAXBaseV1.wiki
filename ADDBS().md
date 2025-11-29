ADDBS(cPath)

Remarks
Adds a backslash to a path if it doesn't already have one.  

Parameters
cPath
A string expression that evaluates to a path.  

Example
? ADDBS("C:\WINDOWS")	&& Returns C:\WINDOWS\


Return Value
Character

Note
ADDBS() does no error checking, so if you send an invalid path, you'll get the invalid path back.

ADDBS() is different from JUSTFULLPATH() which returns the path with a backslash, because if you send "c:\temp" to ADDBS() you'll get "c:\temp\" back where JUSTFULLPATH() would return "c:\".

See Also
DEFAULTEXT( ) Function
FILE( ) Function
FORCEEXT( ) Function
FORCEPATH( ) Function
JUSTDRIVE( ) Function
JUSTEXT( ) Function
JUSTFULLPATH() Function
JUSTFNAME( ) Function
JUSTPATH( ) Function
JUSTSTEM( ) Function
