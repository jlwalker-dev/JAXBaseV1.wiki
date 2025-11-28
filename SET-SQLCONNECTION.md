SET SQLCONNECTION TO sqlobject | cConnectionString


Status
Slated for Version 0.8

Remarks
Specifies a connection to a backend SQL engine that will be used to create a default connection string.  A SQL Object is created using the command CREATEOBJECT("SQLCONNECTION") which will create a JAXBase class that can be used to create a SQL connection.

Parameters
sqlObject
Variable name holding initialized SQL class.

cConnectionString
A connection string used to create a SQL class object.

Example
* CREATE THE SQL OBJECT
MyDB=CREATEOBJECT("sql")

* Just fill in the connection data
WITH MyDB
	.Driver="MYSQL"
	.Server="MyServer"
	.USERID="admin"
	.PASSWORD="BobIsAtHD-3167"
	.DATABASE="JAXCorp"
ENDWITH

* SET THE DEFAULT CONNECTION
SET SQLCONNECTION TO MyDB

SET SQLCONNECTION TO "Driver=MySQL,Server=MyServer,UID=admin,PW=BobIsAtHD-3167,Database=JAX"

* OPEN THE DATABASE AND BROWSE THE OFFICERS TABLE
OPEN DATABASE JAXCorp
SELECT * FROM OFFICERS
? RECCOUNT()
CLOSE DATABASE ALL


 
Notes
You can use JSON functions to easily save or load object properties.

A SQL Class object can be used by the OPEN DATABASE command even if the SQL object is already connected to the database.  The only requirement is that the name used by the OPEN DATABASE command be a different name than the variable name holding the SQL object.

If a SQL Connection String is provided, it is parsed by JAXBase and used to create a SQL connection object.   Variations on parameters (example: UID = User ID = UserID) are considered and if a parameter fails to parse, an error is generated.

See Also
CREATE DATABASE
JSONTOOBJ()
OBJTOJSON()
GETJSONFIELD()
PUTJSONFIELD()
