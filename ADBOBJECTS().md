ADBOBJECTS(ArrayName, cSetting)

Status
Slated for Version 0.6

Remarks
Places the names of tables or views in the current database to an array. 

Parameters
ArrayName
Specifies the name of the array to place the results.  If the array name does not exist, it will be created.  If it does exist, it will be overwritten, and an array of the correct size will be created.

A one dimensional array is created for VIEW and TABLE settings.  A two dimensional array is created for INDEX containing , for each index found, the table, the name of the index, the type of index, and the expression used to create the index.

cSetting
Character expression "index","table" or "view" indicating which to return.

Example
* Interrogate the JAXCorp database that you installed
* onto your MySQL or SQL Server database server using
* the CreateDSNFile program in the TOOLS folder.
CLEAR ALL
CLOSE ALL
CLEAR

SET NAMING TO LOWER
cConnect=DECRYPT(FILETOSTR(_JAXFolder+"\tools\dsn\JAXCorp.dsnx"))
OPEN DATABASE JAXBase USING cConnect
nCount=ADBOBJECTS(gaTables,"table")
DISPLAY MEMORY LIKE gaTables	&& List of all tables


Return Value
Numeric

Note
ADBOBJECTS() will return information for the currently open database.  If there is no database open, then an error will be generated.
This function allows you to directly interrogate the database and retrieve information regarding the data definition in the dialect of the database engine. Notably when using the INDEX setting, you will receive the expression used to create the index using the syntax of that database engine.  MySQL and SQL Server expressions may differ, so care must be taken when writing code to move a table from one server to the other.
A database opened by creating a SQL Class is addressable by the SET DATABASE command using the name property of the SQL Connection.  As an example:
* Open a database using a SQL Class
oSQL1=CREATEOBJECT("SQL")
WITH oSQL1
	.Name="SQLDB1"
	.LoadDSN(DECRYPT(FILETOSTR(_JAXFolder+"\tools\dsn\JAXCorp.dsnx")))
	.Connect()
ENDWITH

IF oSQL1.Connected()=false
	? "Error opening JAXCorp"
ENDIF

* Open the JAXSample database using a dsnx file
cConnect=DECRYPT(FILETOSTR(_JAXFolder+"\tools\dsn\JAXSample.dsnx"))
OPEN DATABASE JAX1 USING cConnect

? DBC()	&& Displays JAXSAMPLE

SELECT DATABASE (oSQL1.Name)
? DBC()	&& Displays JAXCORP


See Also
ADATABASES( ) Function
CREATE Command
CREATE DATABASE Command
CREATE TABLE - SQL Command
CREATOBJECT() Function
DBC() Function
DISPLAY DATABASE Command
INDBC( ) Function
LIST DATABASE Command
OPEN DATABASE Command
SET DATABASE Command
SQL Class
