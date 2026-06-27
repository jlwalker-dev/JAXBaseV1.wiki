SYSID()<br>


### Remarks
Returns a unique sortable time-based character ID.<br>

### Example

	* Demonstrate SYSID()
	CLEAR ALL
	CLOSE ALL
	SET CONSOLE ON
	ACTIVATE CONSOLE
	CLEAR
	
	FOR I=1 to 20
		? SYSID()
	ENDFOR

### Return Value
Character<br><br>

### Notes
The SYSID() is a base 36 representation of the number of 1/10,000 seconds that have passed since January 1, 0001.  <br>

SYSID() is composed of the upper case letters A – Z and the numbers 0 – 9.<br>

SYSID() is intended as a method for stamping something that happensd relative to other similarly stamped events.<br>

SYSID() is guaranteed to be unique for the application, no matter how many threads may be opened by the application. It is possible that multiple applications running at the same time can generate the same SYSID() value.<br><br>


### See Also
[[GUID()]] Function
