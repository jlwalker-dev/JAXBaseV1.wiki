HEXTOINT(cHex)


Status
Slated for Version 0.6

Remarks
Returns a numeric value based on the provided character expression.

Parameters
cHex
Character expression containing a valid hexadecimal expression.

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


Return Value
Numeric value

Note
The hex string may start with "0x" or "0X", which will be trimmed.

Hex strings start at 0x0 with a maximum value of 0xFFFFFFFFFFFFFFFF.

See Also
INTTOHEX()
