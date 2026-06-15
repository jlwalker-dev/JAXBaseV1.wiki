SQLDisconnect(nHandle)<br>

### Remarks
Disconnects the SQL connection indicated by nHandle and releases those resources from memory.<br>

<br>

### Parameters
**nHandle**<br>
Integer value specifying the handle to release.<br>

<br>

### Return Value
Numeric<br>

<br>

### Notes
SQLDISCONNECT( ) returns 1 if the connection is successfully terminated, 2 if the connection does not exist, – 1 if there is a connection level error, and – 2 if there is an environment level error.<br>

<br>

### See Also
[[SQLConnect]]<br>
[[SQLExec]]<br>
[[SQLStringConnect]]<br>
