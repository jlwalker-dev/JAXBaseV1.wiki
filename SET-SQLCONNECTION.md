SET SQLCONNECTION TO sqlobject | cConnectionString<br>


### Remarks
Specifies a connection to a backend SQL engine that will be used to create a default connection string.  A SQL Object is created using the command CREATEOBJECT("SQLCONNECTION") which will create a JAXBase class that can be used to create a SQL connection.<br><br>

### Parameters
**sqlObject**<br>
Variable name holding initialized SQL class.<br>

**cConnectionString**<br>
A connection string used to create a SQL class object.<br><br>

### Example
>`* CREATE THE SQL OBJECT`<br>
>`MyDB=CREATEOBJECT("sql")`<br>
>
>`* Just fill in the connection data`<br>
>`WITH MyDB`<br>
>`	.Driver="MYSQL"`<br>
>`	.Server="MyServer"`<br>
>`	.USERID="admin"`<br>
>`	.PASSWORD="BobIsAtHD-3167"`<br>
>`	.DATABASE="JAXCorp"`<br>
>`ENDWITH`<br>
>
>`* SET THE DEFAULT CONNECTION`<br>
>`SET SQLCONNECTION TO MyDB`<br>
>
>`SET SQLCONNECTION TO "Driver=MySQL,Server=MyServer,UID=admin,PW=BobIsAtHD-3167,Database=JAX"`<br>
>
>`* OPEN THE DATABASE AND BROWSE THE OFFICERS TABLE`<br>
>`OPEN DATABASE JAXCorp`<br>
>`SELECT * FROM OFFICERS`<br>
>`? RECCOUNT()`<br>
>`CLOSE DATABASE ALL`<br>


 
### Notes
You can use JSON functions to easily save or load object properties.<br>

A SQL Class object can be used by the OPEN DATABASE command even if the SQL object is already connected to the database.  The only requirement is that the name used by the OPEN DATABASE command be a different name than the variable name holding the SQL object.<br>

If a SQL Connection String is provided, it is parsed by JAXBase and used to create a SQL connection object.   Variations on parameters (example: UID = User ID = UserID) are considered and if a parameter fails to parse, an error is generated.<br><br>

### See Also
[[CREATE DATABASE]] Command<br>
[[JSONTOOBJ()]] Function<br>
[[OBJTOJSON()]] Function<br>
[[GETJSONFIELD()]] Function<br>
[[PUTJSONFIELD()]] Function<br>
[[SET M through T]]<br>