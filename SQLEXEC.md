SQLEXEC(nHandle [, cSQLCommand [, cCursorName[, aCountInfo]]])<br>

<br>

### Remarks
Sends a SQL statement to the SQL class specified by nHandle.<br>

<br>

### Parameters
**nHandle**<br>
Handle to the data source returned by the SQLCONNECT() or SQLSTRINGCONNECT() function.<br>

**cSQLCommand**<br>
SQL statement to send to the data source.<br>

The SQL statement can contain a parameterized WHERE clause, which creates a parameterized view. You must define all parameters in the WHERE clause before issuing SQLEXEC( ). For example, if the parameters are variables, the variables must be created and initialized before SQLEXEC( ) is issued.<br>

You can include expressions in the SQL statement. Visual FoxPro evaluates all expressions in the SQL statement that you pass before sending them to the data source. Visual FoxPro can evaluate memory variable names, function calls, and expressions enclosed in parentheses as parameter values.<br>

**cCursorName**<br>
Optional character based name of JAXBase cursor to create when saving the retrieving. If you don't include a cursor name, JAXBase uses the default name _SQLRESULT_.<br>

For multiple result sets, the cursor names are appended with an incremented number to the name of the first cursor.<br>

**aCountInfo**
Name of the optional array to create with row count information. If the array doesn’t exist, it is created. The array has five columns: <br>

***Count Info Array***<br>

Column | Type | Description
 -- | -- | --
1 | Character | "0" - No results returned for the query due to either a failure or no matching records.  If a failure, column 3 contains the error code<br>Upper Case String - Alias of the cursor.<br>Empty String - Returned for INSERT, UPDATE, DELETE or other non-query statements
2 | Integer | Number of records affected by the statement
3 | Integer | Error number returned or 0 if no error
4 | Character | Main error message or an empty string
5 | Character | Extra error information or an empty string

<br>

### Notes
The SQL class _ResultInfo_ property contains the [[SQLResult]] object that contains the count information along with other helpful for information for debugging a query.<br>

### See Also
[[SQL]]<br>
[[SQLCONNECT]]<br>
[[SQLDISCONNECT]]<br>
[[SQLResult]]<br>
[[SQLSTRINGCONNECT]]<br>

[[SQL Functions]]<br>