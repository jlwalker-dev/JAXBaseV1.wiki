PRINT eExpression1 [, eExpression2 …]]<br>


### Remarks
Writes one or more expressions to the active console, followed by an end of line expression.<br><br>

### Parameters
**cExpression1 [, cExpression2 …]**<br>
Comma-delimited character expressions containing keys you wish to send to the console.<br><br>

### Example
>`* Demonstrate PRINT`<br>
>`CLEAR ALL`<br>
>`CLOSE ALL`<br>
>`SET CONSOLE ON`<br>
>`ACTIVATE CONSOLE`<br>
>`CLEAR`<br>
>
>`? "HELLO "`<br>
>`PRINT "WORLD!"`<br>

### Note
Using the ? command causes an end of line expression to be sent before the expressions that follow.  While this is expected in XBase languages, many programming languages send the end of line character(s) after.  The PRINT command makes it easier to translate output logic from other languages.<br><br>


### See Also
[[?]] Command<br>
[[??]] Command<br>
