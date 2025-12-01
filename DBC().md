DBC(nWorkArea|cAlias)<br>


### Remarks
Returns the name of the current database.<br><br>

### Parameters
**nWorkArea|cAlias**<br>
Expression indicating the work area or alias to interrogate.<br><br>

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
>`OPEN DATABASE JAXCorp USING cConnect`<br>
>
>`? DBC()	&& Returns JAXCORP`<br>
>`CLOSE DATABASE`<br>
>`? DBC()	&& Return the empty string`<br>


### Return Value
Character<br><br>

### Note
DBC() returns an empty string if there is no current controlling database.<br>

Use SET DATABASE to specify the current controlling database.<br>

If no parameter is provided, DBC() will only return the current controlling database.  Otherwise, if a result set in the specified work area or alias came from a SQL backend, DBC will return that database only if it is still open.  You can use zero (0) to specify the current work area.<br><br>

### See Also
[[CREATE DATABASE]] Command<br>
[[CLOSE DATABASE]] Command<br>
[[OPEN DATABASE]] Command<br>
[[SET DATABASE]] Command<br>
[[SQL Class]]<br>
