WAIT [cExpression] [AT row,col] [TO cVar] [TIMEOUT nSeconds] [CLEAR] [NOWAIT]<br>


### Status
Full functionality slated for Version 1.0<br><br>

### Remarks
Displays a message window in the upper right corner of the monitor.<br><br>

### Parameters
**cExpression**<br>
Character expression of message to display.<br>

**AT row,col**<br>
The row and column to place the message.  <br>

**TO cVar**<br>
Character literal of variable name to return the integer value of the key press.  See INKEY() for values.<br>

**TIMEOUT nSeconds**<br>
nSeconds is a numeric expression indicating how many seconds to wait before clearing the message.<br>

**CLEAR**<br>
Removes the window from the display area.<br>

**NOWAIT**<br>
Display the message and continue execution. The message is displayed until WAIT CLEAR or CLEAR command is issued.<br><br>

### Example
>`* Demonstrate WAIT
>`CLEAR ALL`<br>
>`CLOSE ALL`<br>
>`SET CONSOLE ON`<br>
>`ACTIVATE CONSOLE`<br>
>`CLEAR`<br>
>
>`WAIT WINDOW "Press a key" to lnKey`<br>
>`? lnKey`<br>
