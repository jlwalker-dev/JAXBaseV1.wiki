DROP(cType, cName)<br>

<br>

### Remarks
Deletes a database, index, table, or view.<br>

### Parameters
**cType**<br>
Character describing the type of object to delete (D-Database, I-Index, T-Table, V-View)<br>

**cName**<br>
Character expression holding the name of the object to delete.<br>

<br>

### Returns
Numeric - 0=Success, -1=Failure

<br>

### Notes
When an object is dropped, it cannot be recovered.<br>

If the security of the connection will not allow you to perform the action, an error is added to the AError array.<br>

<br>

### See Also
[[CREATEDATABASE]]<br>
[[CREATEINDEX]]<br>
[[CREATETABLE]]<br>
[[CREATEVIEW]]<br>
[[TRUNCATE]]<br>
<br>
[[SQL]] Class<br>
[[TRUNCATE]]<br>