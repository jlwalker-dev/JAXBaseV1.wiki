DBUSED(cDatabaseName [, aVar])<br>

### Remarks
Returns a value of true (.T.) if the specified database is open.<br><br>

### Parameters
**cDatabaseName**<br>
Character expression of the database to query.<br>

**aVar**<br>
Name of optional array to create.  If the variable name already exists, the value is overwritten.  The array will contain rows containing the following information.

Element | Data Type | Description
 -- | -- | --
1 | Numeric | Data session where this database is open
2 | Character | Alias name of the database
3 | Numeric | Connection handle (>0 for backend SQL databases)
4 | Numeric | SQL Engine type (1=MS SQL, 2=MySQL, 3=PostgreSQL)

The array is sorted by data session and alias name.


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
