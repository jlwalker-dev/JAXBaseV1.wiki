SELECT column1, column2, ... FROM table WHERE lExpression INTO cursorname

<br>

### Remarks
The SELECT statement is used to extract information from a table into a cursor.<br><br>

### Parameters
SELECT **column1, column2, ...**<br>
A list of fields (columns) from the table.  May also use * indicating all.<br>

FROM **table**<br>
Name of the table to extract the data.<br>

WHERE **lExpression**<br>
Logical expression indicating what records should be collected.<br>

INTO **cursorname**<br>
Cursor name is a literal file name or a character expression in parentheses, indicating the alias to use for the cursor that is created.<br><br>

### Example


### Notes
***WARNING:*** JAXBase will not be able to process complex SELECT statements for local tables until after Version 1.0 and may not be able before Version 2.0<br>

Complex SELECT statements will pass through to the active SQL back.  Many JAXBase functions have exact counterparts in most SQL backends (UPPER(), LOWER(), ABS(), etc).  However, care should be taken keep JAXBase 100% SQL compatible.  The SQLFUNC.PRG in tools provides a number of callable functions that will help bridge the gap between JAXBase 1.0 and most SQL engines.<br>

When addressing the table, the system first checks to see if there is an active database selected, and if so, checks for the existence of the table.  If found, sends the SELECT statement to the SQL back end.   If no SQL back end match is found, it will look for an alias of that name.  However, if not found, then it will look for a table in the current search path.<br><br>


### See Also
[[SELECT (DBF)]]<br>
[[DELETE]] Command<br>
[[INSERT]] Command<br>
[[TRUNCATE]] Command<br>
[[UPDATE]] Command<br>
[[ZAP]] Command<br>
[[Supporting Different SQL Engines]]<br>