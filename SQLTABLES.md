SQLTABLES(nHandle [, cTypes] [, cCursorName])<br>

<br>

### Remarks
Saves the names of matching tables to a JAXBase cursor.<br>

<br>

### Parameters
**nHandle**<br>
Specifies the handle to the data source.<br>

**cTypes**
Specifies one or more table types. Valid table types are valid data source-specific table type identifier. If you include a list of table types, separate the table types with commas or semicolons.<br>

All table names in the data source are selected if you omit cTypes or if cTypes is null or the empty string. <br>

You may surround the cTypes with single quotes, but it is not required.<br> 

**cCursorName**<br>
Specifies the name of the JAXBase cursor to which the results are sent. If you don't include a cursor name, SQLRESULT is used. The structure of the table will come back as:

Field | Type | Width
 -- | -- | --
Name | VarChar | 128
Type | VarChar | 30
RecCount | Numeric | 10

<br>

### Return Value
Returns 1 if the cursor is successfully created, 0 if SQLTABLES() is still executing, – 1 if a connection level error occurs, and – 2 if an environment level error occurs.<br>

<br>

### Notes
The following types are always understood and translated, if required, to the backend engine's correct values: TABLE, VIEW, SYSTEM TABLE.<br>

### See Also
[[CREATE CONNECTION]]<br>
[[SQLCONNECT]]<br>
[[SQLDISCONNECT]]<br>
[[SQLEXEC]]<br>
[[SQLSTRINGCONNECT]]<br>
[[SQLGETVIEW]]<br><br>
[[SQL Functions]]<br>
