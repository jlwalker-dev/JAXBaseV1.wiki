### Remark


### Proerties

Property | Data Type | Attributes | Default Value | Description
-- | -- | -- | -- | --
AError | Array | P |   | Array of _ERROR    class for errors captured by the ERROR event, if active.
BaseClass | Character | P | CUSTOM | JAXBase class    this control inherits from
Class | Character | P | CUSTOM | Name of the    class control is based upon
ClassID | Character | P |   | JAXBase object    ID assigned at initialization
ClassLibrary | Character | P |   | Indicates if the    class is part of a class library
BitRate | Numeric |   |   | Gets or sets bit    rate
Channels | Numeric |   |   | Gets or sets    number of channels 1 – mono, 2 – stereo
Sound | Character |   |   | Name of sound    file
Tag | Character |   |   |  



### Methods

Method | Description
-- | --
AddProperty | Adds a property    to an object
AddMethod | Adds a user    defined method to an object
AddObject | Adds an object    to an object
MEUpdate | Allows you to    insert new code into any method or event before initialization and any user    defined method and event after initialization.
Play | Plays the sound    file
Refresh | Repaints the    control and updates any values
Stream | Allows a sound    to be played from a memory variable



### Events

Event | Description
-- | --
Destroy | Executed before    a control is released from memory
Error | Executed if an    unhandled error occurs
Init | Executed when a    control is created
Loaded | Executed when    after a sound file is loaded



### Note


### See Also
[[Class Reference]]