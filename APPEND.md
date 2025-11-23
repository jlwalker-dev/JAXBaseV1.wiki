APPEND


### Status
Slated for after Version 1.0<br><br>

### Remarks
Displays the append screen allowing you to directly apply data to the end of the currently open table or cursor in the work area, if it is not read-only.  If no table or workarea is open, it will generate an error.<br><br>

### Example
>`* Demonstrate APPEND`<br>
>`CLEAR ALL`<br>
>`CLOSE ALL`<br>
>`SET CONSOLE ON`<br>
>`ACTIVATE CONSOLE`<br>
>`CLEAR`<br>
>
>`CREATE TABLE TEST (Name C(30))`<br>
>`APPEND`<br>
>`? RECCOUNT()`<br>
>`USE`<br><br>


### See Also
[[APPEND BLANK]] Command<br>
[[APPEND FROM ARRAY]] Command<br>
[[BROWSE]] Command<br>
[[EDIT]] Command<br>
[[IMPORT]] Command<br>
[[INSERT]] command<br>
[[SELECT – SQL]] Command<br>
