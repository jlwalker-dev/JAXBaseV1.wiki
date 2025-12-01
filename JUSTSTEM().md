JUSTSTEM(cExpression)


Remarks
Returns the stem portion of a file name (filename minus extension).

Parameters
cExpression
Character expression with drive-path-file information.

Example
* Demonstrate 
CLEAR ALL
CLOSE ALL
SET EXCLUSIVE ON
SET CONSOLE ON
ACTIVATE CONSOLE
CLEAR

SET NAMING TO LOWER
? JUSTSTEM("FILE.TXT")			&& Returns "file"
? JUSTSTEM ("c:\TEMP.TEST\")		&& Returns ""
? JUSTSTEM ("c:\TEMP.TEST\Test.jpg")	&& Returns "test"


Return Value
Character

Note
File name validation is not performed.  JUSTSTEM simply strips a file name from the expression, strips the extension from the file name and returns it.  If none is found, an empty string is returned.

SET NAMING TO affects JUSTSTEM().

See Also
JUSTDRIVE()
JUSTEXT()
JUSTFNAME()
JUSTFULLPATH()
JUSTPATH()
SET NAMING Command
