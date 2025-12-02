ISLOWER(cExpression [,lAll [,cIgnore]])<br>


### Remarks
Returns a value of true if the checked characters in the string are alpha and lower case.<br><br>

### Parameters
**cExpresssion**<br>
Character expression to check.<br>

**lAll**<br>
Logical expression indicating if all characters should be checked (default is .F.)<br>

**cIgnore**<br>
Character expression indicating which characters should be ignored (default is empty string).<br><br>

### Example

	* Demonstrate ISLOWER()
	CLEAR ALL
	CLOSE ALL
	SET EXCLUSIVE ON
	SET CONSOLE ON
	ACTIVATE CONSOLE
	CLEAR
	
	? ISLOWER("aBCD")				&& Returns .T.
	? ISLOWER("aBCD",.T.)			&& Returns .F.
	? ISLOWER("alpha-numeric",.T.,"-")	&& Returns .T.


### Return Value
Logical<br><br>

 
### Note
If a non-alpha character or an upper-case alpha character is found during the check, a value of false (.F.) is returned. <br>

If lAll is true (.T.), then all characters are checked, otherwise just the first character.<br>

If cIgnore is omitted, all characters are checked, otherwise if lAll is .F. then the first character that is not ignored will be checked and if lAll is .T. then all characters that are not in cIgnore are checked.  <br><br>

### See Also
[[ISALPHA()]] Function<br>
[[ISUPPER()]] Function<br>
[[LOWER()]] Function<br>
[[UPPER()]] Function<br>
