CREATE CONNECTION [ConnectionName | ?] <br>
&nbsp;&nbsp;&nbsp;&nbsp;[DATASOURCE cDataSourceName] <br>
&nbsp;&nbsp;&nbsp;&nbsp;[USERID cUserID] <br>
&nbsp;&nbsp;&nbsp;&nbsp;[PASSWORD cPassWord] <br>
&nbsp;&nbsp;&nbsp;&nbsp;[DATABASE cDatabaseName] | CONNSTRING cConnectionString]<br>

<br>

### Remarks
Opens the Connection Editor pointed at by [[_JAX]].ConnectionEditor<br>

<br>

### Parameters
**cConnectionName | ?**<br>
If cConnectionName is provided, creates or opens an existing connection from the Connections.SCF file.  Providing ? or a blank connection name will create a new connection.<br>

**cDataSourceName**<br>
The name of the data source.<br>

**cUserID**<br>
A character string which holds the user ID used to access the database stored on the backend SQL engine.<br>

**cPassWord**<br>
A character string representing the password to be used by the backend SQL engine for the indicated user id.<br>

**cDatabaseName**<br>
The database name is used to connect to a local DBC container.  JAXBase currently has extremely limited support for local database containers, so this command is ignored in Version 1.<br>

**cConnectionString**<br>
The connection string used to attach to a SQL backend engine.<br>

<br>

### See Also
[[OPEN DATABASE]] Command<br>
[[SQL]] Class<br>
[[SQL Functions]]<br>
[[Connection Files]]<br>
