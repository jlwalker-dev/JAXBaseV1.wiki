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
SQLDISCONNECT( ) returns the following values:<br>

Value | Description
 -- | --
1 | Connection was successfully terminated
2 | Connection does not exist
– 1 | Connection level error
– 2 | Environment level error

<br>

### See Also
[[SQLConnect]]<br>
[[SQLExec]]<br>
[[SQLStringConnect]]<br><br>
[[SQL Functions]]<br>
