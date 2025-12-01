DBUSED(cDatabaseName)<br>

### Remarks
Returns a value of true (.T.) if the specified database is open.<br><br>

### Parameters
**cDatabaseName**<br>
Character expression of the database to query.<br>

### Example 
>`* Demonstrate DBUSED()`<br>
>`* Interrogate the JAXCorp database that you installed`<br>
>`* onto your MySQL or SQL Server database server using`<br>
>`* the CreateDSNFile program in the TOOLS folder.`<br>
>`CLEAR ALL`<br>
>`CLOSE ALL`<br>
>`SET EXLUSIVIE ON`<br>
>`CLEAR`<br>
>
>`SET NAMING TO LOWER`<br>
>`cConnect=DECRYPT(FILETOSTR(_JAXFolder+"\tools\dsn\JAXCorp.dsnx"))`<br>
>`OPEN DATABASE USING cConnect`<br>
>
>`? DBUSED("JAXCORP")	&& Returns .T.`<br>
>` USE`<br>

### Return Value
Logical<br><br>

### Note
Returns the value true (.T.) if the database is open, otherwise returns false (.F.).<br><br>

### See Also
[[CLOSE DATABASE]] Command<br>
[[CREATE DATABASE]] Command<br>
[[OPEN DATABASE]] Command<br>
[[SQL Class]]<br>
