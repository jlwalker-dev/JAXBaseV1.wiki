ISUPPER(cExpression [,lAll [,cIgnore]])<br>


### Remarks
Returns a value of true if the checked characters in the string are alpha and upper case.<br><br>

### Parameters
**cExpresssion**<br>
Character expression to check.<br>

**lAll**
Logical expression indicating if all characters should be checked (default is .F.)<br>

**cIgnore**
Character expression indicating which characters should be ignored (default is empty string).<br><br>

### Example

	* Demonstrate 
	CLEAR ALL
	CLOSE ALL
	SET CONSOLE ON
	ACTIVATE CONSOLE
	CLEAR
	
	? ISUPPER("ABCd")				&& Returns .F.
	? ISUPPER("ABCD",.T.)			&& Returns .T.
	? ISLOWER("ALPHA-NUMERIC",.T.,"-")	&& Returns .T.


### Return Value
Logical<br><br>

 
### Note
A non-alpha character or lower-case alpha character found during the check, returns false (.F.). <br>

If lAll is true (.T.), then all characters are checked, otherwise just the first character.<br>

If cIgnore is omitted, all characters are checked, otherwise if lAll is .F. then the first character that is not ignored will be checked and if lAll is .T. then all characters that are not in cIgnore are checked.  <br><br>

### See Also
[[ISALPHA()]] Function<br>
[[ISUPPER()]] Function<br>
[[LOWER()]] Function<br>
[[UPPER()]] Function<br>
