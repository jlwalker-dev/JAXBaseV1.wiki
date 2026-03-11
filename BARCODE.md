### Remarks


### Properties


Property | Data Type | Attributes | Default | Description
-- | -- | -- | -- | --
[[AError]] | Array | P |   | Array of _ERROR    class for errors captured by the ERROR event, if active.
[[BaseClass]] | Character | P | CUSTOM | JAXBase class    this control inherits from
[[Class]] | Character | P | _ERROR | Name of the    class control is based upon
[[ClassID]] | Character | P |   | JAXBase object    ID assigned at initialization
[[ClassLibrary]] | Character | P |   | Indicates if the class is part of a class library
[[CalCheckSum]] | Logical |   | .T. | If the value is set to true (.T.), then any required checksum is automatically calculated and added to the text. [[PlainText]] must be set to true (.T.) before the checksum will be calculated.
[[CheckSum]] | Character |   |   | The WRITE method sets this to the calculated checksum if the check sum is calculated.<br>The READ method extracts the check sum and places it into the CheckSum property.  If no checksum was found, it is set to an empty string.
[[DPI]] | Numeric | | 0 | Default is 72, but accepts values from 72 to 1200 which indicate dots per inch.  Scale uses this value when creating the image area.
[[ErrorNo]] | Numeric | R | 0 | JAXBase Error Number (Default is 1525)
[[Picture]] | Character |   |   | Encoded image file read by the Read method or created by the Write method.
[[PlainText]] | Logical |   | .T. | If value is true (.T.), any prefix and suffix information for the text required for the barcode is added.
[[Scale]] | Numeric |   |   | Values above 1 create a taller image, while values less than 1 create a smaller image.  If the resolution of the output device can be determined, a scale of 1 will produce an image approximately 1" tall, otherwise the resolution defaults to 72dpi and scales accordingly.
[[Symbology]] | Numeric |   |   | See Reading and Writing Barcodes
[[Tag]] | Character |   |   | Used to store extra information needed for the program.     It is useful for storing a JSON string.
[[Text]] | Character |   |   | Barcode text to encode or decoded from image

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
AfterRead | Called after a barcode image is decoded with no errors
AfterWrite | Called after a barcode image is created with no errors
Destroy | Called before the class is released from memory
Init| Sets the properties from the parameters passed in
Error | If an error occurs, the error is written to the log, if it is enabled, and a JAXBase    error will be generated.

<br>

### Example




### Notes



### See Also
[[Reading and Writing Barcodes]]<br>
[[Class Reference]]<br>
