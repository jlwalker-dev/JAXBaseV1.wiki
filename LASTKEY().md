LASTKEY()<br>


### Remarks
Returns an integer expression corresponding to the last key pressed.<br><br>

### Example

* Demonstrate  LASTKEY()
	CLEAR ALL
	CLOSE ALL
	SET CONSOLE ON
	ACTIVATE CONSOLE
	CLEAR
	
	? "Press a key"
	? INKEY(0), LASTKEY()


### ### Return Value
Numeric<br>

### Note
The values returned by LASTKEY() are identical to the values returned by INKEY().<br><br>

### See Also
[[INKEY()]] Function<br>
[[READKEY()]] Function<br>
