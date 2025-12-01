FORCEEXT(cFileName, cExtension)


Remarks
Returns a string with the specified filename with its old extension replaced by the specified extension.

Parameters
cFileName
String containing a file name.

cExtension
String containing a file extension without the leading period.

Example
* Demonstrate FORCEEXT()
CLEAR ALL
CLOSE ALL
SET EXCLUSIVE ON
SET CONSOLE ON
ACTIVATE CONSOLE
CLEAR

SET NAMING TO LOWER
? FORCEEXT("counties.dbf","BAK")	&& Returns counties.bak
? FORCEEXT("counties","BAK")	&& Returns counties.bak
? FORCEExt("counties.dbf.","BAK")	&& Returns counties.dbf.bak

Return Value
Character

Note
What FORCEEXT() returns is dictated by the SET NAMING command.

FORCEEXT() does not do any checking.  It assumes that it is being given a legal PathFile name.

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
