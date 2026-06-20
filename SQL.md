### Status
Most properties, methods, and events are working and can connect to a Microsoft SQL Server.

<br>

### Remarks
Used to create a connection to a backend database, such as SQL Server, MySQL, or PostgreSQL

<br>

### Properties
Property | Data Type | Read Only | Description
-- | -- | -- | --
[[AError]] | Array | Y | Array of _ERROR class for errors captured by the ERROR event, if active.
[[AppName]] | Character | |
[[Asynchronous]] | Logical | |
[[AuthType]] | Numeric | | Type of authentication to use<br>0 - OS Authentication<br>1 - User/PW authentication
[[BaseClass]] | Character | Y | JAXBase class this control inherits from
[[BatchMode]] | Logical | | 
[[Class]] | Character | Y |  Name of the class control is based upon
[[ClassID]] | Character | Y | JAXBase object ID assigned at initialization
[[ClassLibrary]] | Character | Y | Indicates if the class is part of a class library
[[Comment]] | Character | | User-defined comment for the control.
[[ConnectString]] | Character | | Holds the string used to connect to the backend database server
[[ConnectTimeOut]] | N |
[[Database]] | Character | | Name of the database in use
[[DataSource]] | Character | | _Not yet supported_
[[Driver]] | Character | | Name of the driver used to make the connection
[[Encryption]] | Numeric | | Specifies if encryption is to be used<br>0 - No encryption<br>1 - Encrypt if available<br>2 - Require encryption
[[Engine]] | Numeric | | Specifies the type of backend database
[[FetchCount]] | Numeric | | Specifies maximum number of records to retrieve - typically used in conjunction with _OrderBy_ property
[[IdleTimeOut]] | Numeric | |
[[IntegratedSecurity]] | Logical | |
[[IsConnected]] | Logical | Y | Indicates if there is an active connection
[[KeyField]] | Character | | Optional primary key field
[[KeyExpression]] | Character | | Optional primary key expression used to get a new key value (e.g. WRKSTNID()+SYSID())
[[Manual]] | Logical | |
[[Name]] | Character | | Name of class
[[ODBCChdbc]] | Numeric | | _Not yet supported_
[[ODBCChstmt]] | Numeric | | _Not yet supported_  
[[OrderBy]] | Character | | _Not yet supported_
[[PacketSize]] | Numeric | | Specifies how many bytes are in each packet
[[Parent]] | Object | Y | Object reference to parent to which this class is attached
[[ParentClass]] | Character | Y | Class of parent
[[Password]] | Character | | Password used to make connection
[[Port]] | Numeric | | Optional value indicating the port in use
[[QueryTimeOut]] | Numeric | | _Not yet supported_
[[ResultInfo]] | Object | | Result information is stored here _Not yet supported_
[[ResultSetName]] | Character | | Name of alias to store records returned from a query, if empty, a name is created using SYSID()
[[Security]] | Numeric | | Sets type of security
[[Server]] | Character | | Name of the connected server
[[Shared]] | Logical | | _Not yet supported_
[[State]] | Numeric | Y | Indicates the state of the connection
[[Status]] | Numeric | | Indicates the state of an executing command or query
[[Tag]] | Character | | User defined information, similar to _Comment_
[[Transactions]] | Numeric | | _Not yet supported_
[[Trust]] | Numeric | | Indicates whether self-signed server certificates are allowed
[[UserID]] | Character | | User ID used to make the connection
[[WaitTime]] | Numeric | | _Not yet supported_

<br>

### Methods
Method | Description
-- | --
[[AddProperty]] | Adds a property to the control.
[[AlterTable]] | Alter a table
[[Connect]] | Initiates a connection with the specified SQL backend server
[[CreateDatabase]] | Create a new database
[[CreateIndex]] | Create a new index
[[CreateTable]] | Create a new table
[[CreateView]] | Create a View
[[Disconnect]] | Disconnect from the SQL backend server
[[Drop]] | Used to drop a database, index, table or view
[[Exec]] | Execute a SQL query or stored procedure
[[GetDatabase]] | Returns an object with database information
[[GetIndex]] | Returns an object with index information
[[GetObjects]] | Returns a list of databases, indexex, tables, or views
[[GetTable]] | Returns an object with table information
[[GetView]] | Returns an object with view information
[[Truncate]] | Remove all records from a table
[[Update]] | Pushes records from the current work area into a SQL table, appending, deleting, or updating as needed

<br>

### Events
Event | Description
-- | --
[[AfterQuery]] | Executed after an action completes
[[Connected]] | Executed when a successful connection is made with the SQL backend server
[[Destroy]] | Executed before a control is released from memory
[[Disconnected]] | Executed when the SQL connection disconnects or breaks
[[Error]] | Executed if an error occurs in the class
[[Fail]] | Executed if an action fails
[[Init]] | Executed when the class is created
[[Success]] | Executed when an action successfully completes

<br>

### Example

	
	mySQL=createobject("SQL")
	
	* Set up a SQL Server connection to the Merlin 
	* server using the jaxtest user
	with mySQL
	    .engine=1
	    .server="myServer"
	    .database="jaxtests"
	    .userid="myID"
	    .password="myPW"
	    .trust=0
	    .connect()
	endwith
	
	if mySQL.IsConnected
	    result=mySQL.Exec("select * from phonebook")
	    ? result,"records returned"
	endif
	


<br>

### Notes
When an action completes, the _ResultInfo_ object is updated before the **Fail** or **Success** events fire.<br>

The **AfterQuery** event is called by the **Fail** and **Success** events.  If you add code to those events, you must use DODEFAULT in order to allow **AfterQuery** to execute.<br>

When _Wait_ = .F., the cursor indicated in _ResultSet_ will be built while the program executes.  Care must be taken to not cause a deadlock condition.<br>

<br>

### See Also
[[SELECT]]<br>
[[SQLGETPROP]]<br>
[[SQLSETPROP]]<br>
[[USE]]<br>

[[Class Reference]]<br>
