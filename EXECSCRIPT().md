EXECSCRIPT(cExpression [eParameter1 [,eParameter2, ...]])


Status
Slated for Version 1.0

Remarks
Enables you to run a character expression holding multiple lines of JAXBase code.

Parameters
cExpression
Character expression holding one or more lines of JAXBase source code.

Example
* Demonstrate EXECSCRIPT()
CLEAR ALL
CLOSE ALL
SET EXCLUSIVE ON
SET CONSOLE ON
ACTIVATE CONSOLE
CLEAR

aString="? [HELLO]"+chr(13)+"? [GOODBYE!]"
EXECSCRIPT(aString)


Return Value
If the script has a RETURN statement, the value passed back will be returned, otherwise a value of true (.T.) is returned.

Note
Code executed by EXECSCRIPT() runs in its own program level, so local variables in the program with EXECSCRIPT are not accessible by the script being run.

If you pass parameters using EXECSCRIPT() then the first line of executable code must be a parameter statement.

See Also
APARAMETERS Command
LPARAMETERS Command
PARAMETERS Command
ON ERROR Command
RETURN Command
Macro Substitution
