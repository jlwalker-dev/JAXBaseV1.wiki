ASSERT lExpression [MESSAGE cMessage [TO CONSOLE cConsole | TO VAR cVariable | TO FILE cFilename] [NODIALOG]<br><br>


### Remarks
If the lExpression resolves to true (.T.) then the message is sent to the debug screen and displayed to a dialog with Debug, Cancel, Ignore, and Ignore All buttons.

Selecting one of the buttons produces the following actions:

Button | Description
-- | --
<b>Debug | Suspends program execution and displays the Trace Window (Version 1.0)
<b>Cancel | Cancels program Execution.
<b>Ignore | Continues program execution.
<b>Ignore All | Performs a SET ASSERT OFF and continues program execution.

<br>

### Parameters
**lExpression**<br>
Logical expression which, if evaluated to true (.T.), sends the optional cMessage to the dialog.<br>

**cMessage**<br>
Optional character expression containing the message to send if lExpression is True (.T.).<br>

**TO CONSOLE cConsole | VAR cVariable | FILE cFilename**<br>
Optionally send the assert message out to a console, a variable, or appends to a text file. <br><br>

### Example
>`* Demonstrate ASSERT`<br>
>`CLEAR ALL`<br>
>`CLOSE ALL`<br>
>`SET CONSOLE ON`<br>
>`ACTIVATE CONSOLE`<br>
>`CLEAR`<br>
>
>`* Send the assert message to the file Asserts.txt`<br>
>`ASSERT 1=1,MESSAGE "Equals test passed" TO Asserts.txt`<br><br>


### Returns
Numeric<br>

 
### Note
An ASSERT brings up the Assert Dialog and requires user intervention, depending on the SET ASSERTS settings.<br>

ASSERT always sends data out to the DEBUGOUT file if DEBUG is ON.<br>

SET ASSERT defaults to ON in the IDE and OFF in the runtime.<br>

If SET ALTERNATE is set to save to a file or printer, then the assert message will be written and what button was selected.<br>

If SET ASSERTS has been set to ON NODIALOG, the ASSERT message will be sent to the active Console and, if ALTERNATE is ON to that device.<br>

If there is nothing after TO VAR or TO FILE, an error will be generated.<br>

TO FILE appends the information from the ASSERT to the specified file in the format of<br>
&nbsp;&nbsp;&nbsp;&nbsp;`ASSERT: <cMessage>`<br>
&nbsp;&nbsp;&nbsp;&nbsp;`RESPONSE: <nResponse>`<br><br>

### See Also
[[SET ALTERNATE]] Command<br>
[[SET ASSERTS]] Command<br>
[[SET CONSOLE]] Command<br>
[[SUSPEND]] Command<br>
[[Trace Window]]
