CREATE DATABASE cDBName [USING cConnection | oDbObject]<br>


### Status
Slated for Version 1<br>

### Remarks
Create a new database to a SQL backend.<br>

### Abbreviation
CREA DATA<br>

### Parameters
**cDBName**<br>
Character literal of the database name to create.<br>

**USING cConnection | oDbObject**<br>
cConection is a string expression with a valid SQL Connection string to the desired server, while oDbObject is a SQL Class object.  <br>

### Example
>`* Demonstrate CREATE DATABASE`<br>
>`CLEAR ALL`<br>
>`CLOSE ALL`<br>
>`SET CONSOLE ON`<br>
>`ACTIVATE CONSOLE`<br>
>`CLEAR`<br>
>
>`MyDB=CREATEOBJECT("sql")`<br>
>
>`* Correct the connection data`<br>
>`WITH MyDB`<br>
>`	.Driver="SQL Server"`<br>
>`	.Server="MyServer"`<br>
>`	.Port=1433	&& Default SQL Server connection`<br>
>`	.USERID="sqladmin"`<br>
>`	.PASSWORD="BobIsAtHD-3167"`<br>
>`	.DATABASE="MASTER"`<br>
>`ENDWITH`<br>
>
>`CREATE DATABASE USING MyDB`<br>


 
### Note
If any problem arises while creating the database, the appropriate error is generated.<br>

The oDbObject does not have to be connected, but the server information must be valid.  Successfully calling the Connect method in a SQL object does not affect using it in the CREATE DATABASE command.  Only the SQL object's connection properties are used by the command to create a new connection.<br>

### See Also
[[CREATE TABLE]] Command<br>
[[OPEN DATABASE]] Command<br>
[[SQL Class]]<br>
[[DBC()]] Function<br>
