DEFAULTEXT(cFileName, cExt)

### Remarks
Returns a string with the specified extension if it does not already have one.<br>

### Parameters
**cFileName**<br>
String containing a file name.<br>

**cExt**<br>
String containing a file extension without the leading period.<br><br>

Example

	* Demonstrate DEFAULTEXT()
	CLEAR ALL
	CLOSE ALL
	SET EXCLUSIVE ON
	SET CONSOLE ON
	ACTIVATE CONSOLE
	CLEAR
	
	SET NAMING TO LOWER
	? DEFAULTEXT("counties.dbf","BAK")	&& Returns counties.dbf
	? DEFAULTEXT("counties","BAK")		&& Returns counties.bak


### Return Value
Character<br>

## Note
What DEFAULTEXT() returns is dictated by the SET NAMING command.<br>

DEFAULTEXT() does not do any checking.  It assumes that it is being given a legal File name.<br><br>

### See Also
[[ADDBS()]] Function<br>
[[FILE()]] Function<br>
[[FORCEPATH()]] Function<br>
[[JUSTDRIVE()]] Function<br>
[[JUSTEXT()]] Function<br>
[[JUSTFNAME()]] Function<br>
[[JUSTFULLPATH()]] Function<br>
[[JUSTPATH()]] Function<br>
[[JUSTSTEM()]] Function<br>
[[SET NAMING]] Command<br>
