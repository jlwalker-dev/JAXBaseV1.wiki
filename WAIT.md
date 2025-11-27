WAIT [cExpression] [AT row,col] [TO cVar] [TIMEOUT nSeconds] [CLEAR] [NOWAIT]


Status
Full functionality slated for Version 1.0
Remarks
Displays a message window in the upper right corner of the monitor.

Parameters
cExpression
Character expression of message to display.

AT row,col
The row and column to place the message.  

TO cVar
Character literal of variable name to return the integer value of the key press.  See INKEY() for values.

TIMEOUT nSeconds
nSeconds is a numeric expression indicating how many seconds to wait before clearing the message.

CLEAR
Removes the window from the display area.

NOWAIT
Display the message and continue execution. The message is displayed until WAIT CLEAR is or CLEAR command is issued.

Example
* Demonstrate
CLEAR ALL
CLOSE ALL
SET CONSOLE ON
ACTIVATE CONSOLE
CLEAR

WAIT WINDOW "Press a key" to lnKey
? lnKey
