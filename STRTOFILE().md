STRTOFILE(cExpression, cFileName [,nFlag])<br>


### Remarks
Write a file or append a string to a file.<br><br>

### Parameters
**cExpression**<br>
Character expression holding a string to write to the file.<br>

**cFileName**<br>
Character expression holding file name to which the string is written.<br>

**nFlag**<br>
Numeric expression indicating how to write the data to the file.
The default is 0 for Overwrite with no terminator.  Values are additive except for 4 & 8 which are mutually exclusive and will generate an error if both bits are set.<br>

Value | Bit | Description
-- | -- | --
1 | 0001 | Overwrite if 0, while 1 indicates to append to the   file.
2 | 0010 | Add text terminator if bit is set.   Windows: character bytes 0x0A and 0x0D (10 and13)   Linux: character byte 0x0D (13)
4 | 0100 | Unicode support slated for Version 2
8 | 1000 | Unicode support slated for Version 2

### Return Value
Numeric<br><br>

### Note
The return value is how many bytes were written to the file.<br><br>

### See Also
[[FILETOSTR()]] Function<br>
[[SET SAFETY]] Command<br>
[[FILE Class]]<br>
