### Status
Ready for full testing<br>

<br>

### Remarks
The Barcode control provides a way to create barcode images and decode existing images.<br>

<br>

### Properties

Property | Data Type | Read Only| Description
-- | -- | -- | --
[[AError]] | Array | Y | Array of _ERROR    class for errors captured by the ERROR event, if active.
[[Anchor]] | Numeric | | Specifies which edges of the control are bound when the parent resizes
[[Backcolor]] | Color | | Specifies the color integer or string to use for the background color.  Default is white 255,255,255
[[BaseClass]] | Character | Y | JAXBase class this control inherits from
[[BorderColor]] | Color | | Specifies the color of the border.  Default is 255,255,255
[[BorderWidth]] | Numeric | | Specifies the width of the border to place around the barcode image.
[[Class]] | Character | Y | Name of the control's class
[[ClassID]] | Character | Y | JAXBase object ID assigned at initialization
[[ClassLibrary]] | Character | Y | Indicates if the class is part of a class library
[[Comment]] | Character |  | Unused by JAXBase, but useful for placing string information into the class object.
[[Forecolor]] | Color |  | Color used to draw the barcode.  Default is black 0,0,0
[[Height]] | Numeric |   | Height, in [[vpixels]]
[[ImageWidth]] | Numeric | | The number of pixels wide the image will be rendered when saved to a file.  Image height is determined by type of barcode.  A 2D barcode has a height identical to the width, while a 1D barcode is 1/4 the height.  A 600 pixel wide 1D barcode therefore has a 150 pixel height.
[[Language]] | Character | | Two-letter code indicating the language under which the class was created.
[[Left]] | Numeric |   | Leftmost position of control in the parent.
[[Name]] | Character | | Name of the control
[[Parent]] | Object | Y | Object reference of the class to which the control is attached.  Null if not attached.
[[ParentClass]] | Character | Y | Name of the parent control's class
[[Picture]] | Character |   | Encoded image file read by the Read method or created by the Write method.
[[Symbology]] | Numeric |   | Code indicating the type of barcode. See [[Reading and Writing Barcodes]]
[[Tag]] | Character |   | Unused by JAXBase, but useful for placing string information into the class object.
[[Top]] | Numeric |   | Topmost position of control in the parent.
[[ToolTipText]] | Character | | Text displayed when the mouse hovers over the control
[[Value]] | Character |   | Barcode text to encode or decoded from image
[[Visible]] | Logical | | A false value (.F.) prevents the control from being displayed
[[Width]] | Numeric |   | Width of control in [[vpixels]]

<br>

### Methods

Method | Description
-- | --
[[AddProperty]] | Adds a property to the control.
[[Move]] | Moves the control to a new position.
[[ReadExpression]] | Used to read an expression as shown on the property sheet of an editor.
[[ReadMethod]] | Used to read the source code of a method. Typically, used by an editor application.
[[Refresh]] | Repaints the control and updates any values.
[[ResetToDefault]] | Resets properties to default value of the control.
[[SaveAsClass]] | Saves the object as a class definition to a class library
[[SetFocus]] | Sets focus to the control.
[[WriteExpression]] | Used to write an expression to the property sheet.
[[WriteMethod]] | Used to overwrite a method of the control by placing in new source code.
[[ZOrder]] | Sets the z-order of the control. A ZOrder of 1 makes it the topmost control.

<br>

### Events

Event | Description
-- | --
[[Click]] | Executed when the user clicks on the control.
[[DblClick]] | Executed when the user double-clicks on the control.
[[Destroy]] | Executed before a control is released from memory.
[[Error]] | Executed if an unhandled error occurs.
[[GotFocus]] | Executed when a control receives focus.
[[Init]] | Executed when a control is created.
[[KeyPress]] | Executed when a key is pressed.
[[Load]] | Executed before a control is created.  Useful for setting environment for the control.
[[LostFocus]] | Executed when a control loses focus.
[[MiddleClick]] | Executed on middle mouse click.
[[MouseDown]] | Executed when a mouse button is pressed.
[[MouseEnter]] | Executed when the user moves the mouse into the control.
[[MouseHover]] | Executed when the mouse hovers over the control.
[[MouseLeave]] | Executed when the user moves the mouse out of the control.
[[MouseMove]] | Executed when the mouse moves over the control.
[[MouseUp]] | Executed when a mouse button is released.
[[MouseWheel]] | Executed when the mouse wheel is scrolled.
[[RightClick]] | Executed on right mouse click.
[[VisibleChanged]] | Executed when the value of the Visible control changes.


<br>


### Notes
When the _value_ property is written to, or the _symbology_ property changes and _value_ is not empty, the barcode is automatically rendered.<br>

If the _value_ property contains characters that are invalid for the symbology (such as special characters), an error is added to the _aerror_ array.<br>

You can set the picture property with a file or registered image name and the associated image will be loaded, triggering an attempt to decode the barcode image.  If it fails, an error will be recorded to _aerror_, and if it succeeds the decoded text will be written to the _value_ property.<br>

1D barcodes are rendered as the _ImageWidth_ wide and one quarter ImageWidth high.  Setting ImageWidth to 600 will create a 1D barcode 150 pixels tall, while a 2D barcode will be 600x600 pixels.<br>

A 2D barcode is centered vertically and may not take up the entire area in either direction, depending on the barcode sybology chosen.

<br>

### See Also
[[Reading and Writing Barcodes]]<br>
[[Class Reference]]<br>
