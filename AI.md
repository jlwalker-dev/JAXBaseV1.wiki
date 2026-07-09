# Under construction
This class will under development until Version 1.0 is released and the properties, methods, and events can and will evolve over time.  The goal is to make this class as easy to use for basic needs yet be capable for extremely sophisticated uses by exposing the various API properties for customization.

<br>

### Remarks
Used to create a connection and interact with an AI, such as GROK, OPENAI, Gemini, or any other supported AI.<br><br>

<br>

### Properties
Property | Data Type | Read Only  | Description
-- | -- | -- | -- 
AError | Array | Y  | Array of _ERROR class for errors captured by the ERROR event, if active.
AI | Character | | AI model to use
Class | Character | Y | Name of the class control is based upon
ClassID | Character | Y | JAXBase object ID assigned at initialization
ClassLibrary | Character | Y | Indicates if the class is part of a class library
ConnectionString | Charcter |  | Connection string to model
Enabled | Logical |  | Indicates if the control can respond to user events
Height | Numeric | | Height of control
History | Array | | List of request/response objects
HistoryMax | Numeric | | Maximum number of history objects to keep (default is 10)
Left | Numeric |   | Leftmost position of control in the parent
[[LANGUAGE]] | Character | | Two-letter code indicating the language under which the class was created.
Name | Character |  | Name of object
Parent | Object |  Y  | Object to which the form is attached
ParentClass | Character | Y | Class of parent object
TimeOut | Numeric | | Number of seconds to wait for model response
Top | Numeric |   | Topmost position of control in the parent
Width | Numeric | | Width of control

<br>

### Methods
Method | Description
-- | --
AddProperty | Adds a property to an object
AddMethod | Adds a user defined method to an object
Connect | Connects to the requested API
Disconnect | Closes the active connection
Request | Request to send to the model and returns response

<br>

### Events
Event | Description
-- | --
Destroy | Executed before a control is released from memory
Error | Executed if an unhandled error occurs
Init | Executed when a control is created
Timeout | Executed if the AI response does not arrive before the timeout expires

<br>

### Notes
The AI class is a non-visual class.  While it can be positioned onto a control along with its size in the form editor, it will not be seen when the form is rendered.<br>

The AI class does not support adding child objects directly to the control, but you can add an object to the property list using the AddProperty method.<br>

It is a best practice to use a separate AI class for each conversation or role.<br>

The History objects are in the format:

Property | Type | Description
 -- | -- | --
Created | DateTime | DateTime value of request
Model | Character | Model use in request
Request | Character | JSON representation of request
Response | Character | JSON representation of response
Instructions| Character | JSON representation of instructions

<br>

### See Also
[[Class Reference]]<br>
[OpenAI API](https://developers.openai.com/api/docs/guides/migrate-to-responses) (External page)