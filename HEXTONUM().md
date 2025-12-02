HEXTONUM(cHex [,nSigned])<br>


### Remarks
Returns a numeric value based on the provided character expression.<br><br>

### Parameters
**cHex**<br>
Character expression containing a valid hexadecimal expression.<br><br>

**nSigned**<br>
Integer value indicating the type of hex value.<br>

Value | Description
-- | --
0 | (default) Positive integer value
1 | Signed integer value (1, 2, 4 or 8 bytes)
2 | Signed float or double (4 or 8 bytes)


Example

	* Demonstrate HEXTONUM()
	CLEAR ALL
	CLOSE ALL
	SET EXCLUSIVE ON
	SET CONSOLE ON
	ACTIVATE CONSOLE
	CLEAR
	
	? HEXTONUM("FFFFFFFFFFFFFFFF",2)
	? HEXTONUM("8F27",1)
	? HEXTONUM("0x01FA")



### Return Value
Numeric value<br><br>

### Note
The hex string may start with "0x" or "0X", which will be trimmed.<br>

If the value is a signed value and there are not enough bytes for the indicated choice, -1 will be returned.<br>

Hex strings start at 0x0 with a maximum value of 0xFFFFFFFFFFFFFFFF.<br><br>

### See Also
[[HEXTOINT()]] Function<br>
[[INTTOHEX()]] Function<br>

