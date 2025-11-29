DRIVETYPE(cDevice)


Status
Slated for Version 0.6

Remarks
Returns the type of the specified device or volume.

Parameters
cDevice
In Windows, a device is a drive letter while in Linux, a device has a name that follows the convention sdX (example: sd0) or nvmeXnY (example: nvme0n1).

Example
* Demonstrate 
CLEAR ALL
CLOSE ALL
SET EXCLUSIVE ON
SET CONSOLE ON
ACTIVATE CONSOLE
CLEAR

ADRIVES(aDriveList)
? DRIVETYPE(aDriveList[1])

Return Value
Numeric

Note
The values returned by DRIVETYPE() are:

Value | Description
-- | --
1 | No type or unknown
2 | Floppy disk
3 | Hard disk
4 | Removable drive or network driver
5 | Optical drive (CD, DVD, Blu-Ray)
6 | RAM drive

See Also
ADRIVES() Function
JUSTDRIVE() Function
