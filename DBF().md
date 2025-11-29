DBF([nWorkArea | cAlias])

Remarks
Returns the name of a table open in a specified work area or opened with the specified alias.

Parameters
nWorkArea
Numeric expression indicating the work area to check.

cTableAlias
Character expression indicating the alias of the table to check.

Example
* Interrogate the JAXCorp database that you installed
* onto your MySQL or SQL Server database server using
* the CreateDSNFile program in the TOOLS folder.
CLEAR ALL
CLOSE ALL
SET CONSOLE ON
ACTIVATE CONSOLE
CLEAR

SET NAMING TO LOWER
cConnect=DECRYPT(FILETOSTR(_JAXFolder+"\tools\dsn\JAXCorp.dsnx"))
OPEN DATABASE USING cConnect
SELECT 1
SELECT * FROM CUSTOMERS INTO CURSOR Cust

SELECT 15
USE (_JAXFolder+"data\counties")

? DBF("cust")	&& Returns jaxcorp!customers
? DBF(1)	&& Returns counties

Return Value
Character

Note
If no parameter is given, the current work area is assumed.

If no table is open in the specified work area, an empty string is returned.

See Also
FIELD( ) Function
NDX( ) Function
SET FULLPATH Command
USE Command
