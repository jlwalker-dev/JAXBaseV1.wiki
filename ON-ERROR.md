ON ERROR Command

### Remarks
Executes a JAXBase Command a runtime error occurs outside a class or Try/Catch/Finally/EndTry structure.

### Parameters
**Command**
Any valid single-line JAXBase command<br><br>

### Example

	ON ERRROR ? "Error",message()
	ERROR "This is an error"


### Notes
The ON ERROR command cannot execute any multi-line command, sush as DO WHILE/ENDDO loop.<br>

Issuing ON ERROR with no command disables that command.<br>

ON ERROR is a global command, therefore there can only be one active ON ERROR command.<br>

Use ON("ERROR") to retrieve the current command for the ON ERROR command.

If an error occurs in a CATCH or FINALLY code block, an Unhandled Exception error will be raised, and the following will occur.
  * If there is a TRY/CATCH above the current one, control will be passed to it
  * If there is no active try, but there is an active ON ERROR command, control will be passed to it
  * Failing to find an active TRY or ON ERROR, the application will halt 

### See Also
[[TRY/CATCH/FINALLY/ENDTRY]]