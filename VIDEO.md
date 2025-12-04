### Remarks


## Properties

Property | Data Type | Attributes | Default Value | Description
-- | -- | -- | -- | --
BaseClass | Character | P | VIDEO | JAXBase class    this control inherits from
Class | Character | P | VIDEO | Name of the    class control is based upon
ClassID | Character | P |   | JAXBase object    ID assigned at initialization
ClassLibrary | Character | P |   | Indicates if the    class is part of a class library
Codec | Character |   |   |  
Duration | Numeric |   |   | Duration in    seconds
FrameRate | Numeric |   |   | Number of frames    per second
Height | Numeric |   |   | Name of sound    file
Tag | Character |   |   |  
Video | Character |   |   | Name of video    file
Width | Numeric |   |   |  



### Methods

Method | Description
-- | --
AddProperty | Adds a property    to an object
AddMethod | Adds a user    defined method to an object
AddObject | Adds an object    to an object
MEUpdate | Allows you to    insert new code into any method or event before initialization and any user    defined method and event after initialization.
Pause | Logical    parameter .T. cause video to pause, .F. to restart if paused
Play | Numeric    parameter indicating at what second of the video to begin playing
Refresh | Repaints the    control and updates any values
Stream | Allows a video    to be loaded from a memory variable



### Events

Event | Description
-- | --
Destroy | Executed before    a control is released from memory
Error | Executed if an    unhandled error occurs
Init | Executed when a    control is created
Loaded | Executed after a    video file is loaded



### Notes


### See Also
[[Class Reference]]<br>