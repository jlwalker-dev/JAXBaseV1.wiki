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
[[AuthType]] | Numericl | | Type of authentication to use<br>0 - OS Authentication<br>1 - User/PW authentication
[[BaseClass]] | Character | Y | JAXBase class this control inherits from
[[Class]] | Character | Y |  Name of the class control is based upon
[[ClassID]] | Character | Y | JAXBase object ID assigned at initialization
[[ClassLibrary]] | Character | Y | Indicates if the class is part of a class library
[[Comment]] | Character | | User-defined comment for the control.
[[ConnectionString]] | Character | | Holds the string used to connect to the backend database server
[[Database]] | Character | | Name of the database in use
[[Driver]] | Character | | Name of the driver used to make the connection
[[Encrypted]] | Numeric | | Specifies if encryption is to be used<br>0 - No encryption<br>1 - Encrypt if available<br>2 - Require encryption
[[Instance]] | Character | Y | Connection instance
[[IsConnected]] | Logical | Y | Indicates if there is an active connection
[[Port]] | Numeric | | Optional value indicating the port in use
[[Server]] | Character | | Name of the connected server
[[State]] | Numeric | Y | Indicates the state of the connection
[[UserID]] | Character | | User ID used to make the connection
[[UserPW]] | Character | | User Password used to make the connection

<br>

### Methods
Method | Description
-- | --
[[AddProperty]] | Adds a property to the control.
[[Connect]] | Initiates a  connection with the specified SQL backend server
[[CreateDatabase]] | Create a new database
[[CreateIndex]] | Create a new index for a table
[[CreateTable]] | Create a new table in a database
[[CreateView]] | Create a new view in a database
[[Disconnect]] | Disconnect from  the SQL backend server
[[Drop]] | Used to drop a database, index, table, or view
[[Exec]] | Execute a SQL query or stored procedure
[[GetIndex]] | Returns an object with the index name, expression, and attributes
[[GetTable]] | Returns a table using JAXBase nomenclature
[[GetView]] | Returns the query used to create the view
[[List]] | Returns a semicolon delimited string of all available databases, indexes, tables or    views
[[Truncate]] | Remove all records from a table
[[Update]] | Pushes records from the current work area into a SQL table

<br>

### Events
Event | Description
-- | --
[[AfterQuery]] | Executed after a query been called, returning query information, status and any available results
[[Connected]] | Executed when a successful connection is made with the SQL backend server
[[Destroy]] | Executed before a control is released from memory
[[Disconnected]] | Executed when the SQL connection disconnects or breaks
[[Error]] | Executed if an error occurs in the class
[[Init]] | Executed when the class is created

<br>

### Example


<br>

### Notes


<br>

### See Also
[[SELECT]]<br>
[[USE]]<br>
[[Class Reference]]<br>
