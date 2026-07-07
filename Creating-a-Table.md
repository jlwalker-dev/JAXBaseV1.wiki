CREATE("T", cTableName, aFieldInfo)

<br>

### Remarks
Creates a table in the current database.<br>

<br>

### Parameters
**"T"** or **"Table"** - flag used to indicate the creation of a table<br>

**cTableName**<br>
Character expression of table name to create.<br>

**aFieldInfo**<br>
Array containing rows of field information in the following format:<br>

Column | Type | Default | Required | Description
 -- | -- | -- | -- | --
1 | Character | | Y | Name of field
2 | Character | | Y | JAXBase field type
3 | Numeric | 10 | Y | Length of field
4 | Numeric | 0 | Y | Precision of field

<br>

### Notes
There are legal field types in all SQL engines that will not translate over to JAXBase Version 1.  Creating SQL Tables with JAXBase will prevent unsupported field types from being used.<br>

<br>

### See Also
[[CONNECT]]<br>
[[DISCONNECT]]<br>
[[CREATEDATABASE]]<br>
[[CREATEINDEX]]<br>
[[CREATEPROCEDURE]]<br>
[[CREATEVIEW]]<br>
<br>
[[SQL]] Class<br>
