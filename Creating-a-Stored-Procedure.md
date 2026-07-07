CREATEP("P", cProcName, cProcCode)<br>

<br>

### Remarks
Creates or overwrites a procedure in the database.<br>

<br>

### Parameters
**"P"** or **"PROC"** or **"PROCEDURE"** - flag indicating the creation of a stored procedure<br>

**cProcName**<br>
Character expression holding the name of the procedure to create or overwrite.<br>

**cProcCode**<br>
Character expression holding the code to be used in the procedure.<br>

<br>

### Notes
The _Schema_ property is attached to the _cProcName_ in order to segregate objects into specific areas.<br>

There is no universal procedure language and each engine will need to have its own syntax supported.<br>

_Schema_ is ignored in MySQL.  While it's possible to have multiple stored procedures in SQL Server and PostgreSQL with the same name but different schemas, MySQL cannot support that because the only schema in MySQL is the database.<br>

<br>

### See Also
[[Creating a Database]]<br>
[[Creating an Index]]<br>
[[Creating a Table]]<br>
[[Creating a View]]<br>
<br>
[[SQL]] Class<br>