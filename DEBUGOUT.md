DEBUGOUT [TO CONSOLE cConsole] eExpression1 [,eExpression2 ...]<br>

### Status
Slated for Version 1<br>

### Remarks
Send information out the active or designated console.<br>

Parameters
**cConsole**<br>
Name of console to send the expressions to.<br>

**eExpression1 [,eExpression2 ...]**<br>
Comma delimited list of expressions to send to the console.<br>

### Note
Versions below Version 2.0 will only have the DEFAULT console.<br>

If the cConsole name is not open, an error will be generated.<br>

If TO cConsole is not specified, the active console is used.<br>

### See Also
[[SET CONSOLE]] Command<br>
[[ACTIVATE CONSOLE]] Command<br>
