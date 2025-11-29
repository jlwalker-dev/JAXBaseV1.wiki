DBUSED(cDatabaseName)


Status
Slated for Version 0.8

Remarks
Returns a value of true (.T.) if the specified database is open.

Parameters
cDatabaseName
Character expression of the database to query.

Example
* Interrogate the JAXCorp database that you installed
* onto your MySQL or SQL Server database server using
* the CreateDSNFile program in the TOOLS folder.
CLEAR ALL
CLOSE ALL
CLEAR

SET NAMING TO LOWER
cConnect=DECRYPT(FILETOSTR(_JAXFolder+"\tools\dsn\JAXCorp.dsnx"))
OPEN DATABASE USING cConnect

? DBUSED("JAXCORP")	&& Returns .T.


Return Value
Logical

Note
Returns the value true (.T.) if the database is open, otherwise returns false (.F.).

See Also
CLOSE DATABASE
CREATE DATABASE
OPEN DATABASE
SQL Class
