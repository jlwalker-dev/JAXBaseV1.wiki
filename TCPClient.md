### Remarks
Used for TCP communications<br>

<br>

## Properties
Property | Data Type | Read Only | Description
-- | -- | -- | -- 
[[Active]] | Boolean | Y | Indicates if the connection is active
[[AError]] | Array | Y | Array containing errors captured by the ERROR event
[[Asynchronous]] | Logical | | _Not yet supported_ Determines if the control runs in Asynchronous mode
[[Available]] | Numeric | Y | Indicates amount of data waiting in the queue
[[BaseClass]] | Character | Y | JAXBase class this control inherits from
[[Binary]] | Logical | | If true (.T.) then binary data is sent/received, otherwise text data is sent/received.
[[BufferedBytes]] | Numeric | Y | Bytes of data waiting in the binary buffer
[[BufferedLines]] | Numeric | Y | Lines waiting in the text buffer
[[Class]] | Character | Y | Name of the class control is based upon
[[ClassID]] | Character | Y | JAXBase object ID assigned at initialization
[[ClassLibrary]] | Character | Y | Indicates if the class is part of a class library
[[Comment]] | Character |   | User-defined comment for the control
[[IsConnected]] | Logical | Y | Returns true (.T.) if the connection is active
[[History]] | Array | | Lines of FTP history in descending order (newest entry first)
[[HistoryMax]] | Numeric | | Number of entries in the history array
[[Host]] | Character | Y | Address of host site
[[Name]] | Character |  | Name of client
[[Parent]] | Object | Y | Object to which the control is attached
[[ParentClass]] | Character | Y | Class of parent object
[[ReceiveBufferSize]] | Numeric | Y | Get or set the receiving buffer size
[[ReceiveTimeOut]] | Numeric | Y | Milliseconds to wait once a read operation is initiated
[[Secure]] | Boolean | Y | True (.T.) indicates that the connection will be a TLS connection
[[SendBuffferSize]] | Numeric | | Get or set the receiving buffer size
[[SendTimeOut]] | Numeric | Y | Milliseconds to wait once a send operation is initiated
[[Socket]] | Numeric | | Port created for communications
[[Status]] | Numeric | Y | Status of the connection
[[Tag]] | Character |   | Unused by JAXBase; good for holding extra information

<br>

### Methods

Method | Description
-- | --
[[AddProperty]] | Adds a property to the control
[[Disconnect]] | Close the connection
[[Command]] | Used to pass a command to the FTP server
[[Connect]] | Create a connection
[[ReadExpression]] | Reads an expression from the property sheet
[[ReadMethod]] | Reads the source code of a method
[[ResetToDefault]] | Resets properties to default values
[[SaveAsClass]] | Saves the object as a class.
[[WriteExpression]] | Writes an expression to the property sheet
[[WriteMethod]] | Writes source code to a method

<br>

### Events

Event | Description
-- | --
[[Connected]] | Executed when a connection is successfully created
[[Destroy]] | Executed before a control is released from memory
[[Disconnected]] | Executes when the connection drops
[[Error]] | Executed if an unhandled error occurs
[[Init]] | Executed when a control is created
[[Load]] | Executed before the control is initialized
[[ReceivedBytes]] | Executed with a binary block is received
[[ReceivedLine]] | Executed with a text line is received
[[StatusChanged]] | Executed when the web control's status changes

<br>

### Notes
The text data sent is always delimited with a carriage return/line feed combination e.g. chr(13)+chr(10)<br>

Each line of text data which is received is always delimited with chr(13)+chr(10) combination, but the delimiters are not passed back to the program by ReadLine method or the ReceivedLine event.

There is a TCPClient for each connection in the TCPServer class.  All properties except for _Comment_ and _Tag_ are marked as read only when created in the TCPServer class.<br>

<br>

### See Also
[[HTTPCLIENT]] class<br>
[[SMS]] class<br>
[[TCPSERVER]] class<br>
[[UDP]] class<br>
[[Class Reference]]<br>
[[Class Reference ‐ Page 2]]<br>
[[Class Reference ‐ Page 3]]<br>

