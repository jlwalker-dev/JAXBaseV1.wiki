DBC()


Remarks
Returns the name of the current database.

Example
* Interrogate the JAXCorp database that you installed
* onto your MySQL or SQL Server database server using
* the CreateDSNFile program in the TOOLS folder.
CLEAR ALL
CLOSE ALL
CLEAR

SET NAMING TO LOWER
cConnect=DECRYPT(FILETOSTR(_JAXFolder+"\tools\dsn\JAXCorp.dsnx"))
OPEN DATABASE JAXCorp USING cConnect

? DBC()	&& Returns JAXCORP
CLOSE DATABASE
? DBC()	&& Return the empty string


Return Value
Character

Note
DBC() returns an empty string if there is no current database.

Use SET DATABASE to specify the current database.

See Also
CREATE DATABASE
CLOSE DATABASE
OPEN DATABASE
SET DATABASE
SQL Class
