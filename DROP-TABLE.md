DROP cTable [FROM cDbName]<br>


### Status
Slated for Version 1.0<br><br>

### Remarks
Drops a table from a SQL database<br><br>

### Parameters
**cTable**<br>
Character literal indicating the name of the SQL table to drop.<br>

**FROM cDbName**<br>
Character literal indicating the name of SQL database that the table is being dropped from.<br><br>

### Note
If the FROM clause is omitted, the currently open database.<br>

When using FROM cDbName, you must have the database open either using the OPEN DATABASE command or creating a connection using the SQL class.<br><br>

### See Also
[[CREATE CURSOR/TABLE]] Command<br>
[[OPEN DATABASE]] Command<br>
[[SQL Class]]<br>

