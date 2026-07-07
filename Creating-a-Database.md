CREATE("D",cDatabaseName)<br>

<br>

### Remarks
Creates a new database in the connected SQL back end.<br>

<br>

### Parameters
**"D"**, **"DB"**, or **"DATABASE"** - flag used to indicate the creation of a database

**cDatabaseName**<br>
Expression containing the name of the database to create.<br>

<br>

### Returns
Numeric - 0 if success, -1 if failure

<br>

### Notes
If the connection does not have authorization to perform the action, or the database already exists, an error is added in AError and -1 is returned.<br>

<br>

### See Also
[[Creating an Index]]<br>
[[Creating a Stored Procedure]]<br>
[[Creating a Table]]<br>
[[Creating a View]]<br>
<br>
[[SQL]] Class<br>
