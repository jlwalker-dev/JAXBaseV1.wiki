### Remarks
Used to create a connection to a backend database, such as SQL Server, MySQL, or PostgreSQL

<br>

### Properties
Property | Data Type | Read Only | Description
-- | -- | -- | --
[[AError]] | Array | Y | Array of _ERROR class for errors captured by the ERROR event, if active.
[[AppName]] | Character | | Name of base program (similar to PROGRAM(0))
[[Asynchronous]] | Logical | | _Not yet supported_ - When true (.T.) control will return to the calling program for most method calls
[[AuthType]] | Numeric | | Type of authentication to use<br>0 - OS Authentication<br>1 - OS or User/PW authentication
[[BaseClass]] | Character | Y | JAXBase class this control inherits from
[[BatchMode]] | Logical | | _Not yet supported_ - When false (.F.), returns one result set at a time when processing multiple individual SELECT statements.<br>Default is true (.T.) and all results are returned before returning control back to the program.
[[Class]] | Character | Y |  Name of the class control is based upon
[[ClassID]] | Character | Y | JAXBase object ID assigned at initialization
[[ClassLibrary]] | Character | Y | Indicates if the class is part of a class library
[[Comment]] | Character | | User-defined comment for the control
[[ConnectString]] | Character | | Holds the string used to connect to the backend database server
[[ConnectTimeOut]] | N | | Number of seconds to wait for a connection to form
[[CursorName]] | Character | | Default name used when creating a cursor
[[CursorResult]] | Character | | Name of cursor created by most recent query
[[CursorCount]] | Character | | Number of records returned in cursor
[[Database]] | Character | | Name of the database in use
[[Driver]] | Character | | Name of the driver used to make the connection
[[Encryption]] | Numeric | | Specifies if encryption is to be used<br>0 - No encryption<br>1 - Encrypt if available<br>2 - Require encryption
[[Engine]] | Numeric | | Specifies the type of backend database
[[IdleTimeOut]] | Numeric | | Number of seconds that elapse before closing a connection due to timeout
[[IntegratedSecurity]] | Logical | | When set to true (.T.), uses the logged in user's information to authenticate with the SQL engine
[[IsConnected]] | Logical | Y | Indicates if there is an active connection
[[Manual]] | Logical | | _Not yet supported_
[[Name]] | Character | | Name of class
[[PacketSize]] | Numeric | | Specifies how many bytes are in each packet
[[Parent]] | Object | Y | Object reference to parent to which this class is attached
[[ParentClass]] | Character | Y | Class of parent
[[Password]] | Character | | Password used to make connection
[[Port]] | Numeric | | Optional value indicating the port in use
[[QueryTimeOut]] | Numeric | | Number of seconds to wait for a query response
[[Schema]] | Character | | The schema used for GETOBJECTS() and CREATE/LIST methods.<br>Schema is not used by MySQL.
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
[[CreateProcedure]] | Create a stored procedure
[[CreateTable]] | Create a new table
[[CreateView]] | Create a View
[[Disconnect]] | Disconnect from the SQL backend server
[[Drop]] | Used to delete a database, index, procedure, table, or view
[[Exec]] | Execute a SQL query or stored procedure
[[GetObjects]] | Returns a list of databases, indexes, tables, or views
[[Truncate]] | Remove all records from a table
[[Update]] | Pushes records from the current work area into a SQL table, appending, deleting, or updating as needed

<br>

### Events
Event | Description
-- | --
[[Connected]] | Executed when a successful connection is made with the SQL backend server
[[Destroy]] | Executed before a control is released from memory
[[Disconnected]] | Executed when the SQL connection disconnects or breaks
[[Error]] | Executed if an error occurs in the class
[[Init]] | Executed when the class is created

<br>

### Example

	
	SQLEngine=createobject("SQL")
	
	* Set up a SQL Server connection to the Merlin 
	* server using the jaxtest database
	with SQLEngine
	    .engine=1
	    .server="myServer"
	    .database="jaxtests"
	    .userid="myID"
	    .password="myPW"
	    .trust=0
	    .connect()
	endwith
	
	if SQLEngine.IsConnected
	    result=SQLEngine.Exec("select * from phonebook")
	    ? result,"records returned"
	endif
	


<br>

### Notes
When _Wait_ = .F., the result cursor will be built while the program executes.  You can read and write to the cursor while the SQL class is populating it, but appending to the cursor during th build is not recommended.  If you must append, use FLOCK() to pause the build.  Note: If you leave the lock on the table and the idle timeout value is reached, the SQL class will post an error.<br>

The SQL class expects each engine to be a version equal to or greater than listed below:

Engine | Minimum Required Version
-- | --
SQL Server | Version 2016
MySQL | Version 5.0.2
PostgreSQL | Version 6.2
Oracle (future support) | Version 7
MongoDB (future support) | Version 8

<br>

### See Also
[[SELECT]]<br>
[[SQLGETPROP]]<br>
[[SQLSETPROP]]<br>
[[USE]]<br>

[[Class Reference]]<br>
