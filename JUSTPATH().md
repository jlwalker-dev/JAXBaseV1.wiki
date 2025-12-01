JUSTPATH(cExpression)


Remarks
Returns the path of the file name expression.

Parameters
cExpression
Character expression with drive-path-file information.

Example
* Demonstrate JUSTPATH()
CLEAR ALL
CLOSE ALL
SET EXCLUSIVE ON
SET CONSOLE ON
ACTIVATE CONSOLE
CLEAR

SET NAMING TO LOWER
? JUSTPATH("FILE.TXT")			&& Returns ""
? JUSTPATH ("c:\TEMP.TEST\")			&& Returns "c:\temp.test"
? JUSTPATH ("c:\TEMP.TEST\Test.jpg")	&& Returns "c:\temp.test"


Return Value
Character

Note
File name validation is not performed.  JUSTPATH simply strips a path from the expression and returns it.  If none is found, an empty string is returned.

SET NAMING TO affects JUSTPATH().

See Also
JUSTDRIVE()
JUSTEXT()
JUSTFNAME()
JUSTFULLPATH()
JUSTSTEM()
SET NAMING Command
