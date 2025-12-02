ROLLBACK()


Status
Slated for Version 0.8

Remarks
Rollback the current SQL transaction.

Example
* Interrogate the JAXCorp database that you installed
* onto your MySQL or SQL Server database server using
* the CreateDSNFile program in the TOOLS folder.
CLEAR ALL
CLOSE ALL
CLEAR

SET NAMING TO LOWER
OPEN DATABASE JAXCorp USING DECRYPT(FILETOSTR(_JAXFolder+"\tools\dsn\JAXCorp.dsnx"))

BEGIN TRANSACTION
JAXCorp.Exec("Insert into log (event) values ("test")")

IF COMMIT()
	? "Committed"
ELSE
	* Failed to commit, so rollback
	IF ROLLBACK()
		? "Rolled back"
	ELSE
		? "Failed to rollback!"
	ENDIF
ENDIF
ENDTRANSACTION


Return Value
Logical

Note
ROLLBACK() should only return a value of false (.F.) if there is no open transaction or the connection to the backend SQL engine is lost.

See Also
BEGIN TRANSACTION Command
COMMIT() Function
ENDTRANSACTION Command
OPEN DATABASE Command
