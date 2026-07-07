CREATE("V", cViewname, cSQLCommand)

<br>

### Remarks
A view is essentially a built-in SELECT statement for "viewing" data in a table simply by selecting the view.  The View editor can be used to ease the process of creating a view.<br>

<br>

### Parameters
**"V"** or **"VIEW"** - flag indicating the creation of a view<br>

**cViewName**<br>
Name of view to create.<br>

**cSQLCommand**<br>
SQL command that will create the view.<br>

### Notes
If the view already exists, the old one is dropped from the database and the new one will take its place.<br>

SQL Server and MySQL allow you to create views that reference tables in other databases, but PostgreSQL does not.  Since JAXBase attempts to maintain cross-platform compatibility, it will not directly support database cross-over.<br>

<br>

### See Also
[[Creating a Database]]<br>
[[Creating an Index]]<br>
[[Creating a Stored Procedure]]<br>
[[Creating a Table]]<br>
<br>
[[SQL]] Class<br>
