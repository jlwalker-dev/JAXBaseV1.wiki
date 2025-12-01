DISKSPACE(cVolumeName [,nType])<br>


### Remarks
Returns the number of bytes of the specified type that are available on the default or specified device or volume.<br><br>

### Parameters
**cVolumeName**<br>
Character expression holding the specified device name or volume.  If empty or omitted, returns the number of free bytes for the device or volume that holds the default directory.<br><br>

### nType
Numeric expression holding one of the following values which specify what to return:<br>

Value | Description
-- | --
1 | Total bytes on the device or volume
2 | Total free bytes on the device or volume (default)
3 | Total amount of free space to the associated user

### Example

	* Demonstrate DISKSPACE()
	CLEAR ALL
	CLOSE ALL
	SET CONSOLE ON
	ACTIVATE CONSOLE
	CLEAR

	? DISKSPACE("",1)


### Return Value
Numeric<br><br>

### Note
DISKSPACE() number of bytes available.  If an error occurs, it returns -1.<br><br>

### See Also
[[HEADER()]] Function<br>
[[RECSIZE()]] Function<br>
[[SET DEFAULT]] Command<br>
