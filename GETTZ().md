GETTZ(var)<br>

### Remarks
Returns the timezone of the Date, DatTime, or ZTime variable.<br><br>

### Parameters
**var**<br>
The value or variable to interogate.

### Example

	PUBLIC gLATime AS ZTIME
	SET TIMEZONE OF gLATime AS Los Angeles
	? GETTZ(gLATime)    && Returns America\Los_Angeles
	? GETTZ(DATETIME()) && Returns the timezone of the workstation

### Notes
A normal Date or DateTime value or variable will return the current timezone of the workstation<br>

The timezone returned will be the same one used in the SET TIMEZONE command, or UTC if a ZTIME value with no alteration to the time zone offset.<br><br>

### See Also
[[NODA()]] Function<br>
[[GETOFFSET()]] Function<br>