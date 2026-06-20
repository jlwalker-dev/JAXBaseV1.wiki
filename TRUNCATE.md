TRUNCATE(cTablName)

<br>

### Remarks
The action of the TRUNCATE method is identical to the [[ZAP]] command for DBFs where all records are removed from a table.<br>

<br>

### Parameters
**cTableName**<br>
Name of table to truncate from the current SQL database.<br>

<br>

### Notes
Like ZAP, a TRUNCATE action cannot be undone.  Once records are truncated, they are lost.<br>

All SQL indexes are updated after a TRUNCATE.<br>

<br>

### See Also
[[APPEND]]<br>
[[DELETE]]<br>
[[INSERT]]<br>
[[RECALL]]<br>
[[ZAP]]<br>
<br>
[[SQL]] Class<br>
