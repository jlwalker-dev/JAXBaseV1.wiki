DRIVETYPE(cDevice)<br>


### Remarks
Returns the type of the specified device or volume.<br><br>

### Parameters
**cDevice**<br>
In Windows, a device is a drive letter while in Linux, a device has a name that follows the convention sdX (example: sd0) or nvmeXnY (example: nvme0n1).<br><br>

### Example

	* Demonstrate 
	CLEAR ALL
	CLOSE ALL
	SET CONSOLE ON
	ACTIVATE CONSOLE
	CLEAR

	ADRIVES(aDriveList)
	? DRIVETYPE(aDriveList[1])


### Return Value
Numeric<br>

### Note
The values returned by DRIVETYPE() are:<br>

Value | Description
-- | --
1 | No type or unknown
2 | Floppy disk
3 | Hard disk
4 | Removable drive or network driver
5 | Optical drive (CD, DVD, Blu-Ray)
6 | RAM drive


### See Also
[[ADRIVES()]] Function<br>
[[JUSTDRIVE()]] Function<br>
