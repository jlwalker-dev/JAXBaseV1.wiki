DISKSPACE(cVolumeName [,nType])


Status
Slated for Version 0.6

Remarks
Returns the number of bytes of the specified type that are available on the default or specified device or volume.

Parameters
cVolumeName
Character expression holding the specified device name or volume.  If empty or omitted, returns the number of free bytes for the device or volume that holds the default directory.

nType
Numeric expression holding one of the following values which specify what to return:

Value | Description
-- | --
1 | Total bytes on the device or volume
2 | Total free bytes on the device or volume (default)
3 | Total amount of free space to the associated user

Example
* Demonstrate 
CLEAR ALL
CLOSE ALL
SET EXCLUSIVE ON
SET CONSOLE ON
ACTIVATE CONSOLE
CLEAR

? DISKSPACE("",1)


Return Value
Numeric

Note
DISKSPACE() number of bytes available.  If an error occurs, it returns -1.

See Also
HEADER() Function
RECSIZE() Function
SET DEFAULT Command
