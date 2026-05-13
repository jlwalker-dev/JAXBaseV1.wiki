### Remarks
Provides a way to play a sound.<br>

<br>

## Properties
Property | Data Type | Read Only | Description
-- | -- | -- | -- 
[[AError]] | Array | Y | Array containing errors captured by the ERROR event.
[[BaseClass]] | Character | Y | JAXBase class this control inherits from
[[Class]] | Character | Y | Name of the class control is based upon
[[ClassID]] | Character | Y | JAXBase object ID assigned at initialization
[[ClassLibrary]] | Character | Y | Indicates if the class is part of a class library
[[Comment]] | Character |   | User-defined comment for the control.
[[File]] | Character | | File to transfer
[[History]] | Array | | Lines of FTP history in descending order (newest entry first)
[[HistoryMax]] | Numeric | | Number of entries in the history array
[[IP]] | Numeric | Y | IP Address
[[Parent]] | Object | Y | Object to which the control is attached.
[[ParentClass]] | Character | Y | Class of parent object.
[[Secure]] | Boolean | Y | True (.T.) indicates that the connection will be a SFTP connection
[[Server]] | Character |   | Name of sound file
[[Status]] | Numeric | Y | Status of the connection
[[Tag]] | Character |   | Unused by JAXBase.  Good for holding extra information.

<br>

### Methods

Method | Description
-- | --
[[AddProperty]] | Adds a property to the control.
[[Command]] | Used to pass a command to the FTP server
[[ReadExpression]] | Reads an expression from the property sheet
[[ReadMethod]] | Reads the source code of a method
[[ResetToDefault]] | Resets properties to default values.
[[SaveAsClass]] | Saves the object as a class.
[[SaveAudio]] | Copies audio track as an MP3
[[WriteExpression]] | Writes an expression to the property sheet
[[WriteMethod]] | Writes source code to a method

<br>

### Events

Event | Description
-- | --
[[Destroy]] | Executed before a control is released from memory
[[Error]] | Executed if an unhandled error occurs
[[Init]] | Executed when a control is created
[[Load]] | Executed before the control is initialized.  Good for setting the environment.
[[StatusChanged]] | Executed when the FTP status changes

<br>

### Notes
The _Video_ property will accept a media name (obtained via REGISTER VIDEO), a valid file name, or a web address of a video clip.<b>

<br>

### See Also
[[REGISTER]] command<br>
[[Sound]]<br>
[[Class Reference]]<br>