A connection table is a table that contains fields related to all known SQL connections.  The Connections.SCF table is the default connection table and its strucure is as follows:

Name | Type | Width | Description
 -- | -- | -- | --
Name | VarChar | 30 | Name of SQL Connection
App | VarChar | 30 | Optional application name using this connection.
EngineType | Numeric | 2 | Integer value indicating type of SQL engine<br>0 - None, 1 - SQL Server, 2 - MySQL, 3 - PostGreSQL
Driver | VarChar | 80 | Name of the driver used to connect tothe backend SQL engine.
Server | VarChar | 30 | Name or IP address of the server hosting the backend SQL engine.
Port | Numeric | 5 | Port number to use during connection (0 = engine default).
Database | VarChar | 128 | Name of SQL database
AuthType | Numeric | 2 | Authentication type for the engine.<br><br>**MS SQL Server**<br>0 - SQL User/Password<br>1 - Windows Authentication<br>2 - Domain Authentication<br><br>**MySQL**<br>0 - SQL User/Password<br>
Encryption | Logical | 1 | If true (.T.), an encrypted connection will be attempted if the engine supports it.  The _Encrypted_ property of the SQL class will signal if an encrypted connection was successfully created.
Integrated | Logical | 1 | If true (.T.), integrated security will be used, if supported by the engine.
Trust | Logical | 1 | If true (.T.), the engine will be instructed to accept self-signed certificates.
UserID | VarChar | 128 | Encrypted version of the User ID used during the connection.  If blank, then the default for the engine is used.  On Windows, it would default to Trusted_Connection=Yes and use the currently signed-in user's information.
Password | VarChar | 128 | Encrypted version of the password used to connect to the SQL Engine.
Comment | VarChar | 254 | User comment for the entry.


### Notes
**WARNING:**<br>
JAXBase is an open-source interpreted language, and the encryption for the password can be broken by anyone determined enough to dig into the underlying code.  JAXBase Version 2 is expected to provide a means to strengthen encryption to the point where most people will not find it worthwhile to crack unless they have physical access to your network.
