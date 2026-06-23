GETOBJECTS(cType, cName [, cCursorName])<br>

<br>

### Remarks
Returns a cursor containing information on the objects that match the requested name.<br>

### Parameters
**cType**<br>
Character expression holding a character signifying the type of object to return.<br>

Character | Object
 -- | --
D | Database
I | Index 
S | Stored Procedure
T | Table
V | View

**cName**<br>
Name of the object to return.  Wildcards * and ? are permitted.<br>

**cCursorName**<br>
Name to use for the cursor.  SQLResult is used if not supplied.<br>

<br>

### Returns
Numeric - 0 if success, -1 if failure<br>

<br>

### Notes
The following depicts the call and cursor structure returned for each type:

**Database**<br>
GETOBJECTS("D", cDbName [, cCursorName])<br>

Field Name | Type | Length | Description
 -- | -- | -- | --
Name   | Character | 128 | Name of database
Tables | Numeric | 10 | Number of tables in the database
Views  | Numeric | 10 | Number of views in the database
Size   | Numeric | 10 | Disk space consumed by the database in K bytes

<br>

**Indexes**<br>
You cannot select a specific index.  You can only retrieve all indexes for one or more tables.<br>
GETOBJECTS("I", cTableName [, cCursorName])<br>

Field Name | Type | Length | Description
 -- | -- | -- | --
Name   | Character | 128 | Name of index
Table  | Character | 128 | Name of table to which index is attached
Type | Character | 1 | Type of index:<br>P - Primary Key<br>I - Regular Index<br>U - Unique Index
Expression | Memo | | Expression used to create the index
Filter | Memo | | Filter expression used to create the index

<br>

**Stored Procedures**<br>
GETOBJECTS("P", cProcName [, cCursorName])<br>
Field Name | Type | Length | Description
 -- | -- | -- | --
Name | Character | 128 | Name of table
SQL | Memo | | The stored procedure

<br>

**Tables**<br>
GETOBJECTS("T", cTableName [, cCursorName])<br>
Field Name | Type | Length | Description
 -- | -- | -- | --
Name | Character | 128 | Name of table
RecCount | Numeric | 10 | Number of records in table
Fields | Memo | | JSON string of field info that can be converted to a cursor using [[JSONTOCURSOR()]]

<br>

**Views**<br>
GETOBJECTS("V", cViewName [, cCursorName])<br>
Field Name | Type | Length | Description
 -- | -- | -- | --
Name | Character | 128 | Name of table
Fields | Memo | | JSON string of field info that can be converted to a cursor using JSONTOCURSOR()
Filter | Memo | | Filter expression used in creating the view
SQL | Memo | | SQL Statement used to create the view

<br>

### Notes
One row is created in the cursor for each matching object.<br>

<br>

### See Also
[[CREATEDATABASE]]<br>
[[CREATEINDEX]]<br>
[[CREATETABLE]]<br>
[[CREATEVIEW]]<br>
<br>
[[SQL]] Class<br>
