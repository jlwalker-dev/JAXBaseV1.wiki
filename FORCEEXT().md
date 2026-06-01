FORCEEXT(cFileName, cExtension)<br>


### Remarks
Returns a string with the specified filename, with its old extension replaced by the specified extension.<br><br>

### Parameters
**cFileName**<br>
String containing a file name.<br>

**cExtension**
String containing a file extension without the leading period.<br><br>

### Example

	* Demonstrate FORCEEXT()
	CLEAR ALL
	CLOSE ALL
	SET EXCLUSIVE ON
	SET CONSOLE ON
	ACTIVATE CONSOLE
	CLEAR
	
	SET NAMING TO LOWER
	? FORCEEXT("counties.dbf","BAK")	&& Returns counties.bak
	? FORCEEXT("counties","BAK")	&& Returns counties.bak
	? FORCEExt("counties.dbf.","BAK")	&& Returns counties.dbf.bak


### Return Value
Character<br><br>

### Note
What FORCEEXT() returns is dictated by the SET NAMING command.<br>

FORCEEXT() does not do any checking.  It assumes that it is being given a legal PathFile name.<br><br>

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
