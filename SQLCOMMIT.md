SQLCOMMIT(nHandle)<br>

<br>

### Remarks
Commits a transaction.

<br>

### Parameters
**nHandle**<br>
Specifies the handle to commit transactions.<br>

<br>

### Notes
The Transactions property needs to be set to Manual (2) using SQLSETPROP() to be able to use SQLCOMMIT() and SQLROOLBACK().

<br>

### See Also
[[CREATE CONNECTION]]<br>
[[SQLEXEC]]<br>
[[SQLROLLBACK]]<br>
[[SQLSETPROP]]<br>
[[SQLSTRINGCONNECT]]<br><br>[[SQL Functions]]<br>
