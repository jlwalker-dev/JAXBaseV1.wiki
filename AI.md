# Under consideration
Further investigation must be done in order to decide if the AI class will be sufficient or if it would be better to have separate classes, such as AI_Grok, AI_OpenAI, AI_Gemini, etc.  The desired scenario is to make an AI class that is then subclassed to create a vendor specific version.<br><br>

### Remarks
Used to create a connection and interact with an AI, such as GROK, OPENAI, Gemini, or any other supported AI.<br><br>


### Properties

Property | Data Type | Read Only  | Description
-- | -- | -- | -- 
AError | Array | Y  | Array of _ERROR class for errors captured by the ERROR event, if active.
AI | Character | |
Class | Character | Y | Name of the class control is based upon
ClassID | Character | Y | JAXBase object ID assigned at initialization
ClassLibrary | Character | Y | Indicates if the class is part of a class library
ConnectionString | Charcter |  |
Enabled | Logical |  | Indicates if the control can respond to user events
Left | Numeric |   | Leftmost position of control in the parent
Name | Character | FORMx | Name of object
Parent | Object |  Y  | Object to which the form is attached
ParentClass | Character | Y | Class of parent object
Top | Numeric |   | Topmost position of control in the parent

<br>

### Methods

Method | Description
-- | --
AddProperty | Adds a property to an object
AddMethod | Adds a user defined method to an object
Connect | Connects to the requested API
Disconnect | Closes the active connection, if there it exists
Request |

<br>

### Events

Event | Description
-- | --
Destroy | Executed before a control is released from memory
Error | Executed if an unhandled error occurs
Response | Executed when a control receives a response from the API
Init | Executed when a control is created

<br>

### Notes



<br>

### See Also
[[Class Reference]]<br>