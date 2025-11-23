ADD TABLE TableName [AS SQLTableName] [TO cDBName] [OVERWRITE] [NODATA]


### Remarks
Specifies the name of the DBF table to copy to an open SQL Database.  <br>

### Parameters
**TableName**<br>
Name of DBF table to copy.<br>

**AS SQLTableName**<br>
If included, allows the renaming of the DBF table, else the table's filename stem will be used.<br>

**TO cDBName**<br>
Specifies the database connection to use, otherwise the current database connection is used.<br>

**OVERWRITE**<br>
If included, allows the overwriting of a SQL table if it exists.<br>

**NODATA**<br>
If included, only the table structure is copied to the SQL database.<br>

### Example
>`* Demonstrate ADD TABLE`<br>
`CLEAR ALL`<br>
`CLOSE ALL`<br>
`SET CONSOLE ON`<br>
`ACTIVATE CONSOLE`<br>
`CLEAR`<br>
>
>`* Assumes a SQL Connection exists to a backend database`<br>
>`OPEN DATABASE TEST USING FILETOSTR("SQLConnect.dsn")`<br>
>
>`CREATE TABLE TEST1 (PKey C(18), Name C(30), Balance N(10,2))`<br>
>
>`* Send the structure to the SQL Server`<br>
>`ADD TABLE (TEST1) OVERWRITE NODATA`<br>
<br><br>
### Note
The JAXBase table fields will be converted to corresponding SQL tables.  For instance, memo fields will be converted to VarChar(MAX) in SQL Server databases and TEXT for MySQL databases.  This command is used to quickly move a DBF into a SQL table.  For better control of the process, see the SQL class.<br><br>

### See Also
[[CLOSE]] Commands<br>
[[CREATE DATABASE]] Command<br>
[[DISPLAY TABLES]] Command<br>
[[OPEN DATABASE]] Command<br>
[[REMOVE TABLE]] Command<br>
[[SELECT DATABASE]] Command<br>
[[SELECT DATASESSION]] Command<br>
[[INDBC()]] Function<br>
[[SQL Class]]<br>
