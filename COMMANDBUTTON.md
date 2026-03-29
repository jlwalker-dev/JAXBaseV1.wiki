### Status
Can be tested, but some properties, methods, and events are not yet functional.<br>

<br>

### Remarks
A command button provides a way to initiate an event by the user to perform an action like moving to a different record, closing a form, or saving data.  When clicked, the CLICK event is executed.<br>

The [[CommandGroup]] control groups a number of CommandButtons that can act as a logically related group, such as navigation or editing controls.<br>

The Caption property is used to specify text that appears on the button, while the Picture property allows you to specify a picture.<br>

### Properties

Property | Data Type | Read Only | Description
-- | -- | -- | -- 
[[AError]] | Array | Y | Array of _ERROR    class for errors captured by the ERROR event, if active.
[[Alignment]] | Numeric | | Specifies the alignment of the caption text.
[[Anchor]] | Numeric | | Defines how the    edges of the control are bound to the edges of the container
[[Autosize]] | Logical |  | Specifies if the control can automatically resize to fit the text in the caption.
[[BorderColor]] | Numeric<br>or Characer | | Integer value representing the RGB border color.
[[BorderStyle]] | Numeric | | Integer value representing border style.
[[BorderWidth]] | Numeric | | Width of the border around the control.
[[Caption]] | Character |   | Hold the text that is displayed by this control
[[Class]] | Character | Y | Name of the class control is based upon
[[ClassID]] | Character | Y | JAXBase object ID assigned at initialization
[[ClassLibrary]] | Character | Y | Indicates if the class is part of a class library
[[Comment]] | Character |   | User-defined comment for the control.
[[ControlSource]] | Character |   | Binds the control to a data source.
[[DisabledPicture]] | Character |   | Picture to display when disabled.
[[DownPicture]] | Character |   | Picture to display when pressed.
[[Enabled]] | Logical |   | Indicates if the control can respond to user events
[[FontBold]] | Logical |   | .T. sets the control's font as bold
[[FontItalic]] | Logical |   | .T. sets the control's font as italics
[[FontName]] | Character |   | Name of font in use
[[FontSize]] | Numeric |   | Size of font
[[ForeColor]] | Numeric |   | Integer value representing the RBG foreground color
[[Height]] | Numeric |   | Height, in [[vpixels]]
[[Left]] | Numeric |   | Leftmost position of control in the parent
[[Name]] | Character |  | Name of object
[[Parent]] | Object | Y | Object to which the form is attached
[[ParentClass]] | Character | Y | Class of parent object
[[Picture]] | Character |   | Picture to display.
[[PicturePosition]] | Numeric |   | Position of the picture relative to the caption.
[[PictureSpacing]] | Numeric | | Number of pixels to set as a margin around the picture
[[RightToLeft]] | Logical |   | Displays text in right to left order
[[TabIndex]] | Numeric |  | This controls position in the tab order of controls
[[TabStop]] | Numeric |   | Indicates if this control can be reached via the TAB key
[[Tag]] | Character |   | User-defined tag.
[[ToolTipText]] | Character |   | Text for the tool tip.
[[Top]] | Numeric |   | Topmost position of control in the parent
[[Value]] | Varies | | Holds variable value type. Used by the CommandGroup class, otherwise it is a user supplied value.
[[Visible]] | Logical |   | If .F. then this control is invisible
[[Width]] | Numeric |   | Width of control
[[WordWrap]] | Logical | | .T. indicates that the text can wrap in the control while .F. indicates that text is clipped



### Methods

Method | Description
-- | --
[[AddProperty]] | Adds a property to the control.
[[Move]] | Moves the control to a new position.
[[ReadExpression]] | Reads an expression.
[[ReadMethod]] | Reads a method.
[[Refresh]] | Repaints the control and updates any values.
[[SaveAsClass]] | Saves the object as a class.
[[SetFocus]] | Sets focus to the control.
[[WriteExpression]] | Writes an expression.
[[WriteMethod]] | Writes a method to the control.
[[ZOrder]]| Sets the z-order of the control.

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
[[Load]] | Executes before the control is initialized.  Useful for setting the environment for the control.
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
[[Valid]] | Executed when changed interactively.
[[VisibleChanged]] | Executed when visibility changes.
[[When]] | Executed to determine if the control can receive focus.


### Example

	oForm=CREATEOBJECT("form")
	WITH oForm
	    .Height=200
	    .Width=200
	    .AutoCenter=.T.
	ENDWITH

	oBtn=CREATEOBJECT("commandbutton")
	WITH oBtn
	    .Left=100
	    .Top=150
	    .Width=50
	    .Caption="Close"
	    .WriteMethod("click","ThisForm.Release")
	ENDWITH
	
	oForm.ADDOBJECT(oBtn)
	oForm.Show()
	READ EVENTS




### See Also
[[CommandGroup]]<br>
[[Form]]<br>
[[Class Reference]]<br>
