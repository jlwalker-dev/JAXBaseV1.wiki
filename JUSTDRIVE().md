JUSTDRIVE(cExpression)<br>


### Remarks
Returns the drive or share for Windows and device for Linux from a character expression.<br><br>

### Parameters
**cExpression**<br>
Character expression with drive-path-file information.<br><br>

### Example

	* Demonstrate JUSTDRIVE()
	CLEAR ALL
	CLOSE ALL
	SET CONSOLE ON
	ACTIVATE CONSOLE
	CLEAR
	
	? JUSTDRIVE("C:\TEMP")	&& Returns "C:" in Windows


### Return Value
Character<br><br>

### Note
If the cExpression is invalid or does not contain drive information, an empty string is returned.<br><br>

### See Also
[[JUSTEXT()]] Function<br>
[[JUSTFNAME()]] Function<br>
[[JUSTFULLPATH()]] Function<br>
[[JUSTPATH()]] Function<br>
[[JUSTSTEM()]] Function<br>

