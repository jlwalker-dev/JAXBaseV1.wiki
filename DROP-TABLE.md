DROP cTable [FROM cDbName]


Status
Slated for Version 1.0
Remarks
Drops a table from a SQL database

Parameters
cTable
Character literal indicating the name of the SQL table to drop.

FROM cDbName
Character literal indicating the name of SQL database that the table is being dropped from.

Note
If the FROM clause is omitted, the currently open database.

When using FROM cDbName, you must have the database open either using the OPEN DATABASE command or creating a connection using the SQL class.

See Also
CREATE TABLE Command
OPEN DATABASE Command
SQL Class

