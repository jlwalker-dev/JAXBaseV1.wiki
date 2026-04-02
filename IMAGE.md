### Remarks
Visual control to place a picture onto a form, container, or page<br>

<br>

### Properties
Property | Data Type | Read Only| Description
-- | -- | -- | --
[[AError]] | Array | Y | Array of _ERROR    class for errors captured by the ERROR event, if active.
[[Anchor]] | Numeric | | Specifies which edges of the control are bound when the parent resizes
[[BaseClass]] | Character | Y | JAXBase class this control inherits from
[[BorderColor]] | Color | | Specifies the color of the border.  Default is 255,255,255
[[BorderStyle]] | Numeric | | Specifies the style of line making up the border
[[BorderWidth]] | Numeric | | Specifies the width of the border to place around the barcode image.
[[Class]] | Character | Y | Name of the control's class
[[ClassID]] | Character | Y | JAXBase object ID assigned at initialization
[[ClassLibrary]] | Character | Y | Indicates if the class is part of a class library
[[Comment]] | Character |  | Unused by JAXBase, but useful for placing string information into the class object
[[Height]] | Numeric |   | Height, in [[vpixels]]
[[ImageHeight]] | Numeric | Y | The number of pixels tall
[[ImageWidth]] | Numeric | Y | The number of pixels wide
[[Left]] | Numeric |   | Leftmost position of control in the parent.
[[Name]] | Character | | Name of the control
[[Parent]] | Object | Y | Object reference of the class to which the control is attached.  Null if not attached.
[[ParentClass]] | Character | Y | Name of the parent control's class
[[Picture]] | Character |   | Encoded image file read by the Read method or created by the Write method.
[[Stretch]] | Numeric | | Tells JAXBase how to handle the image if it does not fit the image area.<br>0 - Center the image and clip the outside edges if it's too large.<br>1 - Stretch or shrink the image, but keep its visual ratio uniform so the image is not distored<br>2 - Stretch or shrink the image to fill the image area
[[Tag]] | Character |   | Unused by JAXBase, but useful for placing string information into the class object.
[[Top]] | Numeric |   | Topmost position of control in the parent.
[[ToolTipText]] | Character | | Text displayed when the mouse hovers over the control
[[Visible]] | Logical | | A false value (.F.) prevents the control from being displayed
[[Width]] | Numeric |   | Width of control in [[vpixels]]

<br>

### Methods
Method | Description
-- | --
[[AddProperty]] | Adds a property to the control.
[[Move]] | Moves the control to a new position.
[[ReadExpression]] | Used to read an expression as shown on the property sheet of an editor.
[[ReadMethod]] | Used to read the source code of a method. Typically, used an editor application.
[[Refresh]] | Repaints the control and updates any values.
[[SaveAsClass]] | Saves the object as a class definition to a class library
[[SetFocus]] | Used to move focus to a control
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
[[GotFocus]] | Executes when a control receives focus
[[Init]] | Executed after the control has been initialized.
[[KeyPress]] | Executes when a key is pressed
[[Load]] | Executed before a control is created.  Useful for setting environment for the control.
[[LostFocus]] | Executes when the control loses focus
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
[[When]] | Executed before the GotFocus event fires providing the option to refuse focus

<br>


### Notes
You can set the picture property with a file or registered image name and the associated image will be loaded.<br>

<br>

### See Also
[[Container]]<br>
[[Form]]<br>
[[Line]]<br>
[[PageFrame]]<br>
[[Shape]]<br>
[[Reading and Writing Barcodes]]<br>
[[Class Reference]]<br>