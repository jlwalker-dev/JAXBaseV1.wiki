APPEND [FIELDS fieldlist] [Scope] [FOR lExpression] [WHILE lExpression]<br>
&nbsp;&nbsp;&nbsp;&nbsp;[NAME name] [NOAPPEND] [NODELETE] [NOMODIFY]<br>
&nbsp;&nbsp;&nbsp;&nbsp;[TITLE cTitle]<br><br>

### Remarks
Displays the append screen allowing you to directly apply data to the end of the currently open table or cursor in the work area, if it is not read-only.  If no table or workarea is open, it will generate an error.<br><br>

### Properties
**FIELDS fieldlist**<br>

**Scope**<br>

**FOR lExpression**<br>

**WHILE lExpression**<br>

**NAME name**<br>

**NOAPPEND**<br>

**NODELETE**<br>

**NOMODIFY**<br>

**TITLE cTitle**<br>





### Example

	* Demonstrate APPEND
	CLEAR ALL
	CLOSE ALL
	SET CONSOLE ON
	ACTIVATE CONSOLE
	CLEAR
	
	CREATE TABLE TEST (Name C(30))
	APPEND
	? RECCOUNT()
	USE


### See Also
[[APPEND BLANK]] Command<br>
[[APPEND FROM ARRAY]] Command<br>
[[BROWSE]] Command<br>
[[EDIT]] Command<br>
[[IMPORT]] Command<br>
[[INSERT]] command<br>
[[SELECT – SQL]] Command<br>
