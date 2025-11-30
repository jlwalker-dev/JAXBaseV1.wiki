ADBOBJECTS(ArrayName, cSetting)<br>


### Remarks
Places the names of tables or views in the current database to an array. <br>

### Parameters
**ArrayName**<br>
Specifies the name of the array to place the results.  If the array name does not exist, it will be created.  If it does exist, it will be overwritten, and an array of the correct size will be created.<br>

A one dimensional array is created for VIEW and TABLE settings.  A two-dimensional array is created for INDEX containing, for each index found, the table, the name of the index, the type of index, and the expression used to create the index.<br>

**cSetting**<br>
Character expression "index","table" or "view" indicating which to return.<br>

### Example
>`* Interrogate the JAXCorp database that you installed`<br>
>`* onto your MySQL or SQL Server database server using`<br>
>`* the CreateDSNFile program in the TOOLS folder.`<br>
>`CLEAR ALL`<br>
>`CLOSE ALL`<br>
>`CLEAR`<br>
>
>`SET NAMING TO LOWER`<br>
>`cConnect=DECRYPT(FILETOSTR(_JAXFolder+"\tools\dsn\JAXCorp.dsnx"))`<br>
>`OPEN DATABASE JAXBase USING cConnect`<br>
>`nCount=ADBOBJECTS(gaTables,"table")`<br>
>`DISPLAY MEMORY LIKE gaTables	&& List of all tables`<br>


### Return Value
Numeric<br><br>

### Note
ADBOBJECTS() will return information for the currently open database.  If there is no database open, then an error will be generated.<br>
This function allows you to directly interrogate the database and retrieve information regarding the data definition in the dialect of the database engine. Notably when using the INDEX setting, you will receive the expression used to create the index using the syntax of that database engine.  MySQL and SQL Server expressions may differ, so care must be taken when writing code to move a table from one server to the other.<br>

A database opened by creating a SQL Class is addressable by the SET DATABASE command using the name property of the SQL Connection.<br>

As an example:<br>

>`* Open a database using a SQL Class`<br>
>`oSQL1=CREATEOBJECT("SQL")`<br>
>`WITH oSQL1`<br>
>`	.Name="SQLDB1"`<br>
>`	.LoadDSN(DECRYPT(FILETOSTR(_JAXFolder+"\tools\dsn\JAXCorp.dsnx")))`<br>
>`	.Connect()`<br>
>`ENDWITH`<br>
>
>`IF oSQL1.Connected()=false`<br>
>`	? "Error opening JAXCorp"`<br>
>`ENDIF`<br>
>
>`* Open the JAXSample database using a dsnx file`<br>
>`cConnect=DECRYPT(FILETOSTR(_JAXFolder+"\tools\dsn\JAXSample.dsnx"))`<br>
>`OPEN DATABASE JAX1 USING cConnect`<br>
>
>`? DBC()	&& Displays JAXSAMPLE`<br>
>
>`SELECT DATABASE (oSQL1.Name)`<br>
>`? DBC()	&& Displays JAXCORP`<br>


### See Also
[[ADATABASES()]] Function<br>
[[CREATE Commands]]<br>
[[CREATOBJECT()]] Function<br>
[[DBC()]] Function<br>
[[DISPLAY DATABASE]] Command<br>
[[INDBC()]] Function<br>
[[OPEN DATABASE]] Command<br>
[[SET DATABASE]] Command<br>
[[SQL Class]]<br>
