FORCESTEM(cFileName, cStem)<br>


### Remarks
Returns a string where the original file stem is replaced with the specified file stem.<br><br>

### Parameters
**cFileName**<br>
String containing a file name.<br>

**cStem**<br>
String containing the new stem.<br><br>

### Example

	* Demonstrate FORCESTEM()
	CLEAR ALL
	CLOSE ALL
	SET CONSOLE ON
	ACTIVATE CONSOLE
	CLEAR
	SET NAMING TO LOWER
	? FORCESTEM("counties.dbf","txt")	&& Returns counties.txt

### Return Value
Character<br><br>

### Note
What FORCESTEM() returns is dictated by the SET NAMING command.  Further, FORCESTEM() does not do any checking.  It assumes that it is being given legal Path and File information.<br><br>

### See Also
[[ADDBS()]] Function<br>
[[DEFAULTEXT()]] Function<br>
[[FILE()]] Function<br>
[[FORCEPATH()]] Function<br>
[[JUSTDRIVE()]] Function<br>
[[JUSTEXT()]] Function<br>
[[JUSTFNAME()]] Function<br>
[[JUSTFULLPATH()]] Function<br>
[[JUSTPATH()]] Function<br>
[[JUSTSTEM()]] Function<br>
[[SET NAMING]] Command<br>

Functions [[F through L]]<br>
