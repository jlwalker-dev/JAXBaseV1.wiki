SQLSTRINGCONNECT([lShared] | [cConnectString [, lSharable]])<br>

<br>

### Remarks
Establishes a connection to a data source using a connection string.<br>

<br>

### Parameters
**lShared**<br>
A logical parameter sent will create a shared connection using the most recent SET CONNECTION TO or CREATE CONNECTION statement.<br>

**cConnectionString**<br>
This string must hold enough information to make a connection to the backend SQL engine.  That is typically Server, Driver, Database, and authentication information.<br>

**lSharable**<br>
This parameter is ignored in Version 1 as all connections are considered shareale.<br>

<br>

### Notes
The SQLCONNECT( ) and SQLSTRINGCONNECT( ) functions return a numeric value as the handle. All SQL functions use a handle to reference the connection.<br>

SQLSTRINGCONNECT( ) always creates a new connection when it successfully makes a connection. The lShared parameter is ignored, and all connections are considered shared in Version 1.<br>

You can use SQLCONNECT( ) to obtain a new statement handle on a shared connection that was opened using SQLSTRINGCONNECT( ).

<br>

### See Also
[[CREATE CONNECTION]]<br>
[[SQLCONNECT]]<br>
[[SQLDISCONNECT]]<br>
[[SQLEXEC]]<br>
[[SQL Functions]]<br>