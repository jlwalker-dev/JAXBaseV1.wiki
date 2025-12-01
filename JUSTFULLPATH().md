JUSTFULLPATH(cExpession)


Remarks
Returns the path of the file name expression ending with a backslash.

Parameters
cExpression
Character expression with drive-path-file information.

Example
* Demonstrate JUSTFULLPATH()
CLEAR ALL
CLOSE ALL
SET EXCLUSIVE ON
SET CONSOLE ON
ACTIVATE CONSOLE
CLEAR

SET NAMING TO LOWER
? JUSTFULLPATH ("FILE.TXT")			&& Returns ""
? JUSTFULLPATH ("c:\TEMP.TEST\")			&& Returns "c:\temp.test\"
? JUSTFULLPATH ("c:\TEMP.TEST\Test.jpg")	&& Returns "c:\temp.test\"


Return Value
Character

Note
File name validation is not performed.  JUSTFULLPATH simply strips a path from the expression and returns it.  If none is found, an empty string is returned.

SET NAMING TO affects JUSTFULLPATH.

See Also
JUSTDRIVE()
JUSTEXT()
JUSTFNAME()
JUSTPATH()
JUSTSTEM()
SET NAMING Command
