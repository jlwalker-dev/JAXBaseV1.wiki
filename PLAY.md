PLAY cExpression1 [, cExpression2 ...] [TIME nDelay)<br>

PLAY MACRO cName [TIME nDelay)<br>


### Status
Slated for after Version 1.0<br><br>

### Remarks
Send keystrokes to the keyboard buffer, with optional delays between each expression or keystroke.<br><br>

### Parameters
**cExpression1 [, cExpression2 …]**<br>
Comma-delimited character expressions containing keys you wish to push to the keyboard buffer.<br>

**MACRO cName**<br>
Character literal of the name of the keyboard macro to execute.<br>

**TIME nDelay**<br>
Numeric expression specifying the delay, in milliseconds, between each MACRO or each line terminated with character 13 (carriage return) .  The carriage return is not sent with the keystrokes.<br>

### Example
>`* Demonstrate PLAY`<br>
>`CLEAR ALL`<br>
>`CLOSE ALL`<br>
>`SET CONSOLE ON`<br>
>`ACTIVATE CONSOLE`<br>
>`CLEAR`<br>
>
>`PLAY "DIRECTORY","{RETURN}","CLEAR","{RETURN}" TIMEOUT 2000`<br>


### Note
This command is different from other dialects.<br>

{RETURN} simulates the ENTER/RETURN key on the keyboard.<br>

### See Also
[[CLEAR TYPEAHEAD]] Command<br>
[[INKEY()]] Function<br>
[[KEYBOARD]] Command<br>
[[MOUSE]] Command<br>
