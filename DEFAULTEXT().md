DEFAULTEXT(cFileName, cExt)

Remarks
Returns a string with the specified extension if it does not already have one.

Parameters
cFileName
String containing a file name.

cExte
String containing a file extension without the leading period.

Example

	* Demonstrate DEFAULTEXT()
	CLEAR ALL
	CLOSE ALL
	SET EXCLUSIVE ON
	SET CONSOLE ON
	ACTIVATE CONSOLE
	CLEAR
	
	SET NAMING TO LOWER
	? DEFAULTEXT("counties.dbf","BAK")	&& Returns counties.dbf
	? DEFAULTEXT("counties","BAK")		&& Returns counties.bak


Return Value
Character

Note
What DEFAULTEXT() returns is dictated by the SET NAMING command.

DEFAULTEXT() does not do any checking.  It assumes that it is being given a legal File name.

See Also
ADDBS() Function
FILE() Function
FORCEPATH() Function
JUSTDRIVE() Function
JUSTEXT() Function
JUSTFNAME() Function
JUSTFULLPATH() Function
JUSTPATH() Function
JUSTSTEM() Function
SET NAMING Command
