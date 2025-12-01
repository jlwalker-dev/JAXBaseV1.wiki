JUSTFNAME(cExpression)


Remarks


Parameters
cExpression
Character expression with drive-path-file information.

Example
* Demonstrate JUSTFNAME()
CLEAR ALL
CLOSE ALL
SET EXCLUSIVE ON
SET CONSOLE ON
ACTIVATE CONSOLE
CLEAR

SET NAMING TO LOWER
? JUSTFNAME("FILE.TXT")			&& Returns "file.txt"
? JUSTFNAME("MyObj.property)		&& Returns "myobj.property"
? JUSTFNAME("c:\TEMP.TEST\Test.jpg")	&& Returns "test.jpg"


Return Value
Character

Note
File name validation is not performed.  JUSTFNAME simply strips a file name from the expression and returns it.  If none is found, an empty string is returned.

SET NAMING TO affects JUSTFNAME.

See Also
JUSTDRIVE()
JUSTEXT()
JUSTFULLPATH()
JUSTPATH()
JUSTSTEM()
SET NAMING Command
