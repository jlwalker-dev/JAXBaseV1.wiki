PRINT eExpression1 [, eExpression2 …]]


Remarks
Writes one or more expressions to the active console followed by an end of line character(s).

Parameters
cExpression1 [, cExpression2 …]
Comma delimited character expressions containing keys you wish to send to the console.

Example
* Demonstrate
CLEAR ALL
CLOSE ALL
SET CONSOLE ON
ACTIVATE CONSOLE
CLEAR

? "HELLO "
PRINT "WORLD!"

Note
Using the ? command causes an end of line character to be sent before the expressions that follow.  While this is expected in XBase languages, many programming languages send the end of line character(s) after.  The PRINT command makes it easier to translate output logic from other languages.


See Also
? Command
?? Command
