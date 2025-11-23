APPEND BLANK [IN nWorkArea | cTableAlias [SESSION nSessionID]]<br>


### Remarks
Appends a blank record to the end of the DBF table.  If APPEND BLANK is applied to a SQL Table then an error is generated.  The Append Window is not open with APPEND BLANK.  You can alter the record with BROWSE, EDIT, or the REPLACE command.<br>

### Parameters
**IN nWorkArea | cTableAlias**<br>
Causes ADD BLANK to create a record in a different work area or table<br><br>

**SESSION nSessionID**<br>
Indicates which session to use.<br>


### Example
>`* Demonstrate APPEND BLANK`<br>
>`CLEAR ALL`<br>
>`CLOSE ALL`<br>
>`SET CONSOLE ON`<br>
>`ACTIVATE CONSOLE`<br>
>`CLEAR`<br>
>
>`CREATE TABLE TEST1 (Name C(20))`<br>
>
>`SELECT 2`<br>
>`CREATE TABLE TEST2 (Name C(20))`<br>
>
>`SELECT 3`<br>
>`CREATE TABLE TEST3 (Name C(20))`<br>
>
>`* Add a blank record to TEST1`<br>
>`APPEND BLANK IN 1`<br>
>
>`* Add a blank record to TEST2`<br>
>`APPEND BLANK IN TEST2`<br>
>
>`CLOSE TABLES ALL`<br><br>

### Note
If the table has a UNIQUE or CANDIDATE index open, you could generate an error if a blank key already exists.<br><br>

### See Also
[[APPEND]] Command<br>
[[APPEND FROM ARRAY]] Command<br>
[[BROWSE]] Command<br>
[[EDIT]] Command<br>
[[IMPORT]] Command<br>
[[INSERT]] command<br>
[[SELECT]] – SQL Command<br>
