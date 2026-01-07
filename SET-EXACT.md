SET EXACT ON|OFF

### Remarks
Specifies if expressions must match character for character when comparing character data, or byte for byte when comparing binary data, to be equivalent.

### Notes
If OFF (default), then if two strings are equal up to the length of the shorter string, and the shorter string is on the right of the equals sign, then the expression is true (.T.).  The following example shows this.<br>

`"hello there"="hello"`

If ON, then the strings must be byte for byte duplicates.

