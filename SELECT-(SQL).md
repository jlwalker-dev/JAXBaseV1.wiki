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
***WARNING:*** JAXBase will not be able to process complex SELECT statements for local tables until after Version 1.0 and may not be able before Version 2.0





### See Also
