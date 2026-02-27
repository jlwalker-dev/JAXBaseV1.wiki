### Remarks
Used to create a connection and interact with an AI, such as GROK, OPENAI, Gemini, or any other supported AI.<br>


### Properties

Property | Data Type | Attributes |   | Description
-- | -- | -- | -- | --
AError | Array | P |   | Array of _ERROR class for errors captured by the ERROR event, if active.
Class | Character | P | LABEL | Name of the class control is based upon
ClassID | Character | P |   | JAXBase object ID assigned at initialization
ClassLibrary | Character | P |   | Indicates if the class is part of a class library
Enabled | Logical |   | .T. | Indicates if the control can respond to user events
Left | Numeric |   | 0 | Leftmost position of control in the parent
Name | Character | C | FORMx | Name of object
Parent | Object | R |   | Object to which the form is attached
ParentClass | Character | P |   | Class of parent object
Top | Numeric |   | 0 | Topmost position of control in the parent


### Methods

Method | Description
-- | --
AddProperty | Adds a property to an object
AddMethod | Adds a user defined method to an object
Connect | Connects to the requested API
Disconnect | Closes the active connection, if there it exists
Request |


### Events

Event | Description
-- | --
Destroy | Executed before a control is released from memory
Error | Executed if an unhandled error occurs
Response | Executed when a control receives a response from the API
Init | Executed when a control is created


### Notes



### See Also
[[Class Reference]]<br>