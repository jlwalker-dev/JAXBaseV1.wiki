CONNECT([cConnectionString])<br>

<br>

### Remarks
Attempts to connect to a backend SQL engine.<br>

<br>

### Parameters
**cConnectionString**<br>
An optional character expression that contains connection information for connecting to a SQL engine.<br>

Examples of valid connection strings that are cross-platform compatible:
	
	Server=myServerAddress;Database=myDatabase;User Id=myUsername;Password=myPassword;TrustServerCertificate=True;
	Driver=ODBC Driver 18 for SQL Server;Server=myServer;Database=myDB;UID=myUser;PWD=myPass;Encrypt=yes;

<br>

### Returns
Numeric - 0=Success, -1=failure

<br>

### Notes
When a connection string is provided, it is broken up and values are placed in the respective class properties.  If no connection string is provided, then the properties already available are used.<br>

The _Status_ property contains a 0+ value indicating current connection status.<br>

<br>

### See Also
[[CONNECTED]]<br>
[[DISCONNECT]]<br>
[[DISCONNECTED]]<br>
<br>
[[SQL]] Class<br>
