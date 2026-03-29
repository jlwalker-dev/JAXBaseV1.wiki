### Remarks
Provides a way to play a sound.<br>

<br>

## Properties
Property | Data Type | Read Only | Description
-- | -- | -- | -- 
[[AError]] | Array | Y | Array containing errors captured by the ERROR event.
[[BaseClass]] | Character | Y | JAXBase class this control inherits from
[[BitRate]] | Numeric | Y | Audio bit rate of loaded media
[[Class]] | Character | Y | Name of the class control is based upon
[[ClassID]] | Character | Y | JAXBase object ID assigned at initialization
[[ClassLibrary]] | Character | Y | Indicates if the class is part of a class library
[[Comment]] | Character |   | User-defined comment for the control.
[[Duration]] | Numeric |   | Duration of video clip in seconds
[[Location]] | Numeric | | Current location, in seconds
[[Loop]] | Logical | | If set to true (.T.), the video will automatically replay after it ends.
[[Name]] | Character |   | Name of object.
[[Parent]] | Object | Y | Object to which the control is attached.
[[ParentClass]] | Character | Y | Class of parent object.
[[Sound]] | Character |   | Name of sound file
[[SoundLevel]] | Numeric | | Percentage of original sound level (0 - 200)
[[Status]] | Numeric | | Sets or returns the video play mode<br>0 - Stop<br>1 - Play<br>2 - Pause
[[Tag]] | Character |   | 

<br>

### Methods

Method | Description
-- | --
[[AddProperty]] | Adds a property to the control.
[[ReadExpression]] | Reads an expression.
[[ReadMethod]] | Reads a method.
[[ResetToDefault]] | Resets properties to default values.
[[SaveAsClass]] | Saves the object as a class.
[[SaveAudio]] | Copies audio track as an MP3
[[WriteExpression]] | Writes an expression.
[[WriteMethod]] | Writes a method to the control.

<br>

### Events

Event | Description
-- | --
[[Destroy]] | Executed before a control is released from memory.
[[Error]] | Executed if an unhandled error occurs.
[[Init]] | Executed when a control is created.
[[Load]] | Executed before the control is initialized.  Good for setting the envrionment.
[[StatusChanged]] | Executed when the video status changes

<br>

### Notes
The _Video_ property will accept a media name (obtained via REGISTER VIDEO), a valid file name, or a web address of a video clip.<b>

<br>

### See Also
[[REGISTER]] command<br>
[[Sound]]<br>
[[Class Reference]]<br>