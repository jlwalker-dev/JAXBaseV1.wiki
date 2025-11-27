UNLOCK [RECORD nRecord] [IN nWorkArea | cAlias] [ALL]<br>


### Status
Slated for Version 0.8<br><br>

### Remarks
Releases a locked record, multiple records, a file lock on a table, or all locks on all open tables.<br><br>

### Parameters
**RECORD nRecord**<br>
Numeric expression specifying record to unlock.<br>

**IN nWorkArea | cAlias**<br>
Numeric work area literal or character literal of alias name of table to unlock.<br>

**ALL**<br>
Releases all locks on all tables.<br><br>

### Example
>`* Demonstrate UNLOCK`<br>
>`CLEAR ALL`<br>
>`CLOSE ALL`<br>
>`SET CONSOLE ON`<br>
>`ACTIVATE CONSOLE`<br>
>`CLEAR`<br>
>
>`USE (_JAXFolder+"data\polldata")`<br>
>`? LOCK(0)`<br>
>`? RLOCK(5)`<br>
>`? ISFLOCKED()`<br>
>`UNOCK ALL`<br>
>`? ISFLOCKED()`<br>


### Note
Specifying record 0 releases a header lock, otherwise releases a record lock for a specific record.<br>

Record locks can only be released by the user that creates the locks.<br><br>

### See Also
[[FLOCK()]] Function<br>
[[LOCK()]] Function<br>
[[RLOCK()]] Function<br>
[[USE]] Command<br>
