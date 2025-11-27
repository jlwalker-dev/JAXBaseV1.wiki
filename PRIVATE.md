PRIVATE var1 [,var2 [,var3...]]


Remarks
The PRIVATE command creates a variable or array whose scope is the currently executing code module and any code modules after that point.  All variable elements are set to .F. upon initialization
Parameters
Variable list containing variables or array declarations.

Example
LOCAL a,b,c[3]
DISPLAY memory like *

A	LOC L .F.
B	LOC L .F.
C	LOC A
	(1) L .F.
	(2) L .F.
	(3) L . F.


Note
Some xBase languages use the LOCAL command as a flag setting and can have wildcards in the variable name so that if a matching variable is created, it is marked as local.  JAXBase expects you to specify the exact variable name.
If the variable is a private variable that was created in the current scope, an error will be thrown.

See Also
LOCAL
PUBLIC
