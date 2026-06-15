SQLTRANSACTION(nHandle, cCommand)<br>

<br>

### Parameters
**nHandle**<br>

**cCommand**<br>
The cCommand is a character value and the allowed commands are:<br>

Command | Description
 -- | --
B | Begin transaction
C | Commit transaction
R | Rollback transaction

<br>

### Returns
Logical

### Notes
The return value of .T. is returned if the command succeeds<br>

You can nest as many transactions as allowed by the backend engine, but only the most recent transaction is affected by SQLTRANSACTION.<br>

If the command fails, a JAXBase error is raised and the current transaction rolls back all changes created during the transaction, and the current transaction is closed.<br>

### See Also
[[SQLConnect]]<br>
[[SQLDISCONNECT]]<br>
[[SQLEXEC]]<br>
[[SQLSTRINGCONNECT]]<br>
[[SQLTRANSACTION]]<br><br>
[[SQL Functions]]<br>
