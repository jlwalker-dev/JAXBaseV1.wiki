CLOSE DATASESSION nID | ALL<br>


### Remarks
Close the current data session, the indicated data session ID, or all user data sessions.<br>

### Parameters
**nExpression**<br>
Numeric literal indicating which data session to close.<br>

**ALL**<br>
Close all active user data sessions.

### Example
>`* Demonstrate CLOSE DATASESSION`<br>
>`CLEAR ALL`<br>
>`CLOSE ALL`<br>
>`SET CONSOLE ON`<br>
>`ACTIVATE CONSOLE`<br>
>`CLEAR`<br>
>
>`* Initialize and close data session 2`<br>
>`SELECT DATASESSION 2`<br>
>`A=2`<br>
>`CLOSE DATASESSION (A)`<br>

### Note
When a datasession is closed, all cursors and tables are closed, and all SQL connections are dropped.<br>
