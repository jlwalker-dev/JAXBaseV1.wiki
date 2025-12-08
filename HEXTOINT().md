HEXTOINT(cHex)<br>


### Remarks
Returns a numeric value based on the provided character expression.<br><br>

### Parameters
**cHex**<br>
Character expression containing a valid hexadecimal expression.<br><br>

Example

	* Demonstrate HEXTOINIT()
	CLEAR ALL
	CLOSE ALL
	SET EXCLUSIVE ON
	SET CONSOLE ON
	ACTIVATE CONSOLE
	CLEAR
	
	? HEXTOINT("F")
	? HEXTOINT("0x01FA")


### Return Value
Numeric value<br><br>

### Note
The hex string may start with "0x" or "0X", which will be trimmed.<br>

An invalid hex string will return -1 as a result.<br>

Hex strings start at 0x0 with a maximum value of 0xFFFFFFFFFFFFFFFF.<br><br>

### See Also
[[INTTOHEX()]] Function<br>
