EXEC(cSQLStatement [, cCursorName])<br>

<br>

### Parameters
**cSQLStatment**<br>
Character expression holding a valid SQL Statement.<br>

**cCursorName**<br>
Name of cursor where results are placed.  If a cursor name is not provided the SQLResult is used.<br>

<br>

### Returns
Numeric - 0+ = Success, number of records returned or affected, -1 = Failure<br>

### Notes
If a table or cursor with the same alias name is already opened, then it is closed and that alias name is used to hold the results.<br>

The created cursor holding the results is always placed into the lowest open work area and that work area is made the active work area.<br>

All cursors are created as read-only unless the _writeable_ property is set to true (.T.).<br>

<br>

### See Also
[[CONNECT]]<br>
[[DISCONNECT]]<br>
<br>
[[SQL]] class<br>




