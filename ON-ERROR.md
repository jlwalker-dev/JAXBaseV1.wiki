ON ERROR Command

### Status
Slated for Version 1.0 - Deprecated for Version 2.0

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

### See Also
[[TRY/CATCH/FINALLY/ENDTRY]]