JUSTEXT(cExpression)


Remarks
Returns the extension from a file name in a character expression.

Parameters
cExpression
Character expression with drive-path-file information.

Example
* Demonstrate JUSTEXT()
CLEAR ALL
CLOSE ALL
SET EXCLUSIVE ON
SET CONSOLE ON
ACTIVATE CONSOLE
CLEAR

SET NAMING TO LOWER
? JUSTEXT("FILE.TXT")			&& Returns "txt"
? JUSTEXT("MyObj.property)			&& Returns "property"
? JUSTEXT("c:\TEMP.TEST\Test.jpg")	&& Returns "jpg"


Return Value
Character

Note
File name validation is not performed.  JUSTEXT simply strips a file name from the expression and returns anything after the last period.  If none is found, an empty string is returned.

SET NAME TO affects JUSTEXT().  

See Also
JUSTDRIVE()
JUSTFNAME()
JUSTFULLPATH()
JUSTPATH()
JUSTSTEM()
SET NAMING Command
