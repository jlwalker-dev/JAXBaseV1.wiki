### Remarks


### Properties

Property | Data Type | Default Value | Description
-- | -- | -- | --
AError | Array |   | _Error array of errors    captured during execution of a method or event
BaseClass | Character | SOUND | JAXBase class    this control inherits from
Class | Character | SOUND | Name of the    class control is based upon
ClassLibrary | Character |   | Indicates if the    class is part of a class library
ConnectionString | Character |   |  
Database | Character |   |  
Driver | Character |   |  
Encrypted | Logical |   |  
Instance | Character |   |  
IsConnected | Logical | .F. |  
Port | Numeric |   |  
Server | Character |   |  
State | Numeric |   | 0 – Closed or      not initialized                  3 – Executing                             1 – Open                  4 – Fetching                             2 – Connecting                  5 – Broken | 0 – Closed or      not initialized | 3 – Executing | 1 – Open | 4 – Fetching | 2 – Connecting | 5 – Broken
0 – Closed or      not initialized | 3 – Executing
1 – Open | 4 – Fetching
2 – Connecting | 5 – Broken
UserID | Character |   |  
UserPW | Character |   |  



### Methods

Method | Description
-- | --
AddProperty | Adds a property    to an object
Connect | Initiates a    connection with the specified SQL backend server
CreateDatabase | Create a new    database
CreateIndex | Create a new    index for a table
CreateTable | Create a new table    in a database
CreateView | Create a new view    in a database
Disconnect | Disconnect from    the SQL backend server
Drop | Used to drop a    database, index, table, or view
Exec | Execute a SQL query    or stored procedure
GetIndex | Returns an    object with the index name, expression, and attributes
GetTable | Returns a table    using JAXBase nomenclature
GetView | Returns the    query used to create the view
List | Returns a    semicolon delimited string of all available databases, indexes, tables or    views
Truncate | Remove all    records from a table
Update | Pushes records    from the current work area into a SQL table



### Events

Event | Description
-- | --
Connected | Executed when a    successful connection is made with the SQL backend server
Destroy | Executed before    a control is released from memory
Disconnected | Executed when    the SQL connection disconnects or breaks
Error | Executed if an    error occurs in the class
Init | Executed when the    class is created



### Note


### See Also
[[Class Reference]]<br>
