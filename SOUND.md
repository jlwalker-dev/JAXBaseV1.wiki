### Remark


### Proerties

Property | Data Type | Read Only | Description
-- | -- | -- | -- 
[[AError]] | Array | Y | Array of _ERROR class for errors captured by the ERROR event, if active.
[[BaseClass]] | Character | Y | JAXBase class this control inherits from
[[BitRate]] | Numeric | Y | Bit rate of loaded media's audio track
[[Class]] | Character | Y | Name of the class control is based upon
[[ClassID]] | Character | Y | JAXBase object ID assigned at initialization
[[ClassLibrary]] | Character | Y | Indicates if the class is part of a class library
[[Comment]] | Character | | 
[[Sound]] | Character |   | Name of sound file
[[Tag]] | Character |   |   



### Methods

Method | Description
-- | --
AddProperty | Adds a property to an object
AddMethod | Adds a user defined method to an object
AddObject | Adds an object to an object
Play | Plays the sound file
Refresh | Repaints the control and updates any values
SaveAudio | Copies audio track as an MP3
Stream | Allows a sound to be played from a memory variable
WriteMethod | Allows you to insert new code into any method or event before initialization and any user    defined method and event after initialization.



### Events

Event | Description
-- | --
Destroy | Executed before a control is released from memory
Error | Executed if an unhandled error occurs
Init | Executed when a control is created
Loaded | Executed when after a sound file is loaded



### Note


### See Also
[[Video]]<br>
[[Class Reference]]