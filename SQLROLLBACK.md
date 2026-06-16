SQLROLLBACK(nHandle)<br>

<br>

### Remarks
Restores the data to its original state and ends the transaction.

<br>

### Parameters
**nHandle**<br>
Specifies the handle to commit transactions.<br>

<br>

### Notes
The Transactions property needs to be set to Manual (2) using SQLSETPROP() to be able to use SQLCOMMIT() and SQLROLLBACK().<br>

If in nested transactions, all transactions are canceled.<br>

<br>

### See Also
[[CREATE CONNECTION]]<br>
[[SQLEXEC]]<br>
[[SQLCOMMIT]]<br>
[[SQLSETPROP]]<br>
[[SQLSTRINGCONNECT]]<br><br>[[SQL Functions]]<br>
