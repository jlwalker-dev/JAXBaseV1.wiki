NAMING(cExpr, nNaming)<br>


### Remarks
Returns cExpr using JAXBase file naming indicated by nNaming.<br>

### Parameters
**cExpr**<br>
Character expression to change case.<br>

**nNaming**<br>
Integer value for which naming rule to use.<br>

Value | Description
-- | --
0 | Leave as is.  No   case changes
1 | Return string in upper case.
2 | Return string in lower case.
3 | Return string in lower case except for the following, if they are alpha characters:<br>First character in the string<br>First character after any special character or space

<br>

### Example

	* Demonstrate Naming
	CLEAR ALL
	CLOSE ALL
	SET CONSOLE ON
	ACTIVATE CONSOLE
	CLEAR
	
	cTest=_JAXFolder+"data\counties.dbf"
	? NAMING(cTest,1)	&& Upper case
	? NAMING(cTest,3)	&& Proper case


### Return Value
Character<br><br>

### See Also
[[LOWER()]] Function<br>
[[PROPER()]] Function<br>
[[UPPER()]] Function<br>
