ASSERT lExpression [MESSAGE cMessage [TO CONSOLE cConsole | TO VAR cVariable | TO FILE cFilename] [NODIALOG]<br><br>


### Remarks
If the lExpression resolves to true (.T.) then the message is sent to the debug screen and displayed to a dialog with Debug, Cancel, Ignore, and Ignore All buttons.

Selecting one of the buttons produces the following actions:

**Debug ** | Suspends program execution and displays the Trace Window (Version 1.0)
**Cancel ** | Cancels program Execution.
**Ignore ** | Continues program execution.
**Ignore All** | Performs a SET ASSERT OFF and continues program execution.

### Parameters
**lExpression**
Logical expression which, if evaluated to true (.T.), sends the optional cMessage to the dialog.

**cMessage**
Optional character expression containing the message to send if lExpression is True (.T.).

**TO CONSOLE cConsole | VAR cVariable | FILE cFilename**
Optionally send the assert message out to a console, a variable, or appends to a text file. 

### Example
* Demonstrate
CLEAR ALL
CLOSE ALL
SET CONSOLE ON
ACTIVATE CONSOLE
CLEAR

* Send the assert message to the file Asserts.txt
ASSERT 1=1,MESSAGE "Equals test passed" TO Asserts.txt


### Returns
Numeric

 
### Note
An ASSERT brings up the Assert Dialog and requires user intervention, depending on the SET ASSERTS settings.

ASSERT always sends data out to the DEBUGOUT file if DEBUG is ON.

SET ASSERT defaults to ON in the IDE and OFF in the runtime.

If SET ALTERNATE is set to save to a file or printer, then the assert message will be written and what button was selected.

If SET ASSERTS has been set to ON NODIALOG, the ASSERT message will be sent to the active Console and, if  ALTERNATE is ON to that device.

If there is nothing after TO VAR or TO FILE, an error will be generated.

TO FILE appends the information from the ASSERT to the specified file in the format of
	ASSERT: <cMessage>
	RESPONSE: <nResponse>

### See Also
[[SET ALTERNATE]] Command<br>
[[SET ASSERTS]] Command<br>
[[SET CONSOLE]] Command<br>
[[SUSPEND]] Command<br>
[[Trace Window]]
