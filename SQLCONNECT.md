SQLCONNECT([nHandle])<br>

SQLCONNECT([cConnectionName | cDataSourceName [, cUserID [, cPassword [, lShared, [nSession]]]])<br>

<br>

### Parameters
**nHandle**
Handle to be created for the underlying connection that is represented by nHandle. The new handle uses the settings provided from nHandle instead of using the default settings.  The handle must exist, otherwise an error will be raised.<br>

**cConnectionName**<br>
When using CREATE CONNECTION or the Connection Designer to create a named connection, you can configure the connection by specifying a data source name, user ID, and password. When using the named connection in SQLCONNECT( ) as cConnectionName, you can pass values different from those in the named connection for the optional cUserID and cPassword parameters. These passed values are used instead of the user ID and password in the named connection specified by cConnectionName.<br>

When creating a new connection, the cConnectionName parameter refers to a named connection in the current session. <br>

When creating a new statement handle based on an existing connection, the cConnectionName parameter refers to a previous connection.<br>

In JAXBase, the lShared parameter is ignored, and all connections are opened in private mode inside the data session.<br>


**cDataSourceName**<br>
Name of data source instead of connection.<br>

**cUserID**<br>
User ID to use when opening this connection.<br>

**cPassword**<br>
Password to use when opening this connection.<br>

**lShared**<br>
Specifies if this connection is shared. (JAXBase ignores this parameter as all connections are opened in private mode in version 1).<br>

**nSessionID**<br>
All SQL connections are assigned to the current data session and cannot be accessed from another data session.  The nSessionID parameter allows you to create a connection based on an existing connection in the session indicated by nSessionID.<br>

<br>

### Notes
You can use SQLConnect() to obtain a new handle created by a connection opened using SQLSTRINGCONNECT() or set up using the CREATE CONNECTION command.<br>

<br>

### See Also
[[CREATE CONNECTION]]<br>
[[SQLDISCONNECT]]<br>
[[SQLEXEC]]<br>
[[SQLSTRINGCONNECT]]<br><br>
[[SQL Functions]]<br>

