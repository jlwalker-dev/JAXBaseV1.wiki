CLOSE DATABASE cDatabaseName | ALL<br>


### Status
Slated for Version 1<br>


### Remarks
Close the current active database.<br>

### Parameters
**cDatabaseName**<br>
Name of database to close.<br>

**ALL**<br>
If ALL is used, then all active databases are closed.<br>

### Note
When a database is closed, all active transactions are abandoned and data is discarded.<br>

If the cDatabaseName is not open, an error message is generated.<br>
 
