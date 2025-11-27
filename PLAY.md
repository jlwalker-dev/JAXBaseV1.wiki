PLAY cExpression1 [, cExpression2 ...] [TIME nDelay)
PLAY MACRO cName [TIME nDelay)


Status
Slated for after Version 1.0

Remarks
Send keystrokes to the keyboard buffer with optional delays between each expression or keystroke.

Parameters
cExpression1 [, cExpression2 …]
Comma delimited character expressions containing keys you wish to push to the keyboard buffer.

MACRO cName
Character literal of the name of the keyboard macro to execute.

TIME nDelay
Numeric expression specifying the delay, in milliseconds, between each MACRO or each line terminated with character 13 (carriage return) .  The carriage return is not sent with the keystrokes.

Example
* Demonstrate
CLEAR ALL
CLOSE ALL
SET CONSOLE ON
ACTIVATE CONSOLE
CLEAR

PLAY "DIRECTORY","{RETURN}","CLEAR","{RETURN}" TIMEOUT 2000


Note
This command is different than other dialects.

{RETURN} simulates the ENTER/RETURN key on the keyboard. For more information, please see the chapter o.

See Also
CLEAR TYPEAHEAD Command
INKEY() Function
KEYBOARD Command
MOUSE Command
