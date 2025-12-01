DBF([nWorkArea | cAlias])<br>

### Remarks
Returns the name of a table open in a specified work area or opened with the specified alias.<br><br>

### Parameters
**nWorkArea**<br>
Numeric expression indicating the work area to check.<br>

**cTableAlias**<br>
Character expression indicating the alias of the table to check.<br><br>

### Example
>`* Interrogate the JAXCorp database that you installed`<br>
>`* onto your MySQL or SQL Server database server using`<br>
>`* the CreateDSNFile program in the TOOLS folder.`<br>
>`CLEAR ALL`<br>
>`CLOSE ALL`<br>
>`SET CONSOLE ON`<br>
>`ACTIVATE CONSOLE`<br>
>`CLEAR`<br>
>
>`SET NAMING TO LOWER`<br>
>`cConnect=DECRYPT(FILETOSTR(_JAXFolder+"\tools\dsn\JAXCorp.dsnx"))`<br>
>`OPEN DATABASE USING cConnect`<br>
>`SELECT 1`<br>
>`SELECT * FROM CUSTOMERS INTO CURSOR Cust`<br>
>
>`SELECT 15`<br>
>`USE (_JAXFolder+"data\counties")
>
>`? DBF("cust")	&& Returns jaxcorp!customers`<br>
>`? DBF(1)	&& Returns counties`<br>

<br>

### Return Value
Character<br><br>

### Note
If no parameter is given, the current work area is assumed.<br>

If no table is open in the specified work area, an empty string is returned.<br><br>

### See Also
[[FIELD()]] Function<br>
[[NDX()]] Function<br>
[[SET FULLPATH]] Command<br>
[[USE]] Command<br>
