### Remarks


### Properties


Property | Data Type | Read Only| Description
-- | -- | -- | --
[[AError]] | Array | Y | Array of _ERROR    class for errors captured by the ERROR event, if active.
[[BaseClass]] | Character | Y | JAXBase class    this control inherits from
[[Class]] | Character | Y | Name of the    class control is based upon
[[ClassID]] | Character | Y | JAXBase object    ID assigned at initialization
[[ClassLibrary]] | Character | Y | Indicates if the class is part of a class library
[[ErrorNo]] | Numeric | Y | JAXBase Error Number (Default is 1525)
[[Height]] | Numeric |   | Height, in pixels.
[[Left]] | Numeric |   | Leftmost position of control in the parent.
[[Picture]] | Character |   | Encoded image file read by the Read method or created by the Write method.
[[Symbology]] | Numeric |   | See [[Reading and Writing Barcodes]]
[[Tag]] | Character |   | Used to store extra information needed for the program.
[[Top]] | Numeric |   | Topmost position of control in the parent.
[[Value]] | Character |   | Barcode text to encode or decoded from image
[[Width]] | Numeric |   | 150 | Width of form

<br>

### Methods

Method | Description
-- | --
Read |  Returns the barcode information read from the image area
Write |  Create a graphic representation of the barcode in the image area

<br>

### Events
Event | Description
-- | --
Destroy | Called before the class is released from memory
Error | If an error occurs, the error is written to the log, if it is enabled, and a JAXBase error will be generated.
Init| Called after the class has instantiated

<br>


### Notes
When the _value_ property is written to, or the _symbology_ property changes and _value_ is not empty, the barcode is automatically rendered.<br>

If the _value_ property contains characters that are invalid for the symbology (such as special characters), an error is added to the _aerror_ array.<br>

<br>

### See Also
[[Reading and Writing Barcodes]]<br>
[[Class Reference]]<br>
