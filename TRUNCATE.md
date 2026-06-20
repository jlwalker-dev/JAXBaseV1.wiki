**JAXBase Command**<br>
&nbsp;&nbsp;&nbsp;&nbsp;TRUNCATE [TABLE [database!]tableName] [IN nWorkArea | cAlias [SESSION nSessionID]]<br>

**SQL Method**<br>
&nbsp;&nbsp;&nbsp;&nbsp;sqlobjec.TRUNCATE(tablName)

<br>

### Remarks
TRUNCATE is identical to the [[ZAP]] command and is included to more easily support syntax for back end SQL engines.<br><br>

<br>

### Notes
Like ZAP, a TRUNCATE command cannot be undone.  Once records are truncated, they are lost.<br>

<br>

### See Also
[[APPEND]]<br>
[[DELETE]]<br>
[[INSERT]]<br>
[[RECALL]]<br>
[[ZAP]]<br>
<br>
[[SQL]] Class<br>
