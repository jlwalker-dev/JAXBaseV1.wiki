COPY TABLE _cDestName_ TO [_cDatabaseName_.]_cSourceName_ [WITH DATA]<br>

COPY TABLE FROM [_cDatabaseName_.]_cSourceName_ AS _cDestName_ [WITH DATA]<br><br>

### Description
Copies the structure and indexes of a SQL of JAXBase table to a destination folder or database.  Optionally copies all data.<br><br>

### Parameters
**_cDestName_** - SQL database table or JAXBase table with optional path created by the command.<br>

**_cSourceName** - SQL database table or JAXBase table with optional path used as the source table.

**_cDatabaseName.** - Optional SQL database name.  If excluded, the current SQL database is used.<br>

**WITH DATA** - Optional clause indicating that all data should be copied along with the structure and indexes.<br>

<br>

### Notes
The table structure is created, then data is added to the destination table if requested, after which the indexes are created.<br>

If an index expression is unsupported by the destination data engine, an error will occur and the index will not be created.  Processing will continue with the next index.  Errors are stored in the AErrors property of the SQL class.<br>

