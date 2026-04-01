### Status
Can be tested, but mask, format, and several other properties, methods, and events need to be completed.<br>

<br>

### Remarks
The TEXTBOX is one of the primary ways of allowing the user to enter information.  It has the ability to handle all data types and provides the ability to format input.<br>

<br>

### Properties
Property | Data Type | Read Only | Description
-- | -- | -- | -- 
[[AError]] | Array | Y | Array of _ERROR class for errors captured by the ERROR event, if active.
[[Alignment]] | Numeric | | The alignment of text in the control
[[Anchor]] | Numeric  |  |    
[[BackColor]] | Numeric |   | Integer representing the RBG color of the background or string in the format 255\|255\|255
[[BackStyle]] | Numeric | | Determines if the background is opaque (1) or transparent (0).
[[BaseClass]] | Character | Y | JAXBase class this control inherits from
[[BorderColor]] | Numeric | | Integer value representing the RGB border color.
[[BorderStyle]] | Numeric |   | Border style:<br>0 – None<br>1 – Fixed Single<br>2 – Fixed Dialog<br>3 – Sizable (Default)
[[BorderWidth]] | Numeric | | Width of the border around the control.
[[Class]] | Character | Y |  Name of the class control is based upon
[[ClassID]] | Character | Y | JAXBase object ID assigned at initialization
[[ClassLibrary]] | Character | Y | Indicates if the class is part of a class library
[[Comment]] | Character |   | User-defined comment for the control.
[[ControlSource]] | Character |   | Binds the control to a data source
[[DisabledBackColor]] | Numeric<br>or Character | Y | Background color when disabled.
[[DisabledForeColor]] | Numeric<br>or Character | Y | Foreground color when disabled.
[[Enabled]] | Logical |   | Indicates if the form can respond to user events
[[FontBold]] | Logical |   | .T. sets the control's font as bold
[[FontItalic]] | Logical |   | .T. sets the control's font as italics
[[FontName]] | Character |   | Name of font to use
[[FontSize]] | Numeric |   | Size of font
[[ForeColor]] | Numeric |   | Color of font
[[Format]] | Character | | Format code indicating the type of value (see table below).
[[Height]] | Numeric |   | Height in [[vpixels]]
[[HideSelection]] | Logical | | Indicates if selected text appears selected when a control loses focus
[[Increment]] | Numeric | | The amount that the value changes for each up or down click
[[InputMask]] | Character | | Characters describing how to format the input display
[[KeyboardHightValue]] | Numeric | | The highest value allowed using keyboard input
[[KeyboardLowvalue]] | Numeric | | The lowest value allowed using keyboard input
[[Left]] | Numeric |   | Leftmost position of control in the display area
[[Margin]] | Numeric | | Specifies the spacing around the borders of the control
[[Name]] | Character |  | Name of control
[[NullDisplay]] | Character | | Text displayed for null values
[[Parent]] | Object | Y | Object to which the control is attached
[[ParentClass]] | Character | Y | Class of parent object
[[ReadOnly]] | Logical |   | When .T., the user cannot modify its contents
[[RightToLeft]] | Logical |  | Scale Factor between Text and Graphic user interfaces
[[SelLength]] | Numeric | |
[[SelStart]] | Numeric | |
[[SelText]] | Numeric | |
[[SelectOnEntry]] | Logical | | Specifies if the contents of the control should be selected when the control receives focus
[[SelectedBackColor]] | Numeric<br>or Character | | Background color when selected.
[[SelectedForeColor]] | Numeric<br>or Character | | Foreground color when selected.
[[SpinnerHightValue]] | Numeric | | The highest value allowed using up/down arrows
[[SpinnerLowValue]] | Numeric | | The lowest value allowed using up/down arrows
[[TabIndex]] | Numeric |   | This control's position in the tab order of controls.
[[TabStop]] | Logical |   | Indicates if this control can be reached via the TAB key.
[[Tag]] | Character |   | User-defined tag.
[[Text]] | Character  | Y |  Returns all text in the text-entry area of the control
[[ToolTipText]] | Character |   | Text for the tool tip.
[[Top]] | Numeric |   | Topmost position of control in display area
[[Value]] | |   | Returns the value of the text, such as numeric, date, datetime, logical.<br>When assigning to Value, the data type placed into it determines its return value <br>(e.g. Numeric in Numeric out, Logical in Logical out, etc) unless overridden by a Format @ control.
[[Visible]] | Logical |   | 
[[Width]] | Numeric |   | Width of control

<br><br>
### Methods
Method | Description
-- | --
[[AddProperty]] | Adds a property to the control.
[[Move]] | Moves the control to a new position.
[[ReadExpression]] | Reads an expression.
[[ReadMethod]] | Reads a method.
[[Refresh]] | Repaints the control and updates any values.
[[ResetToDefault]] | Resets properties to default values.
[[SaveAsClass]] | Saves the object as a class.
[[SetFocus]] | Sets focus to the control.
[[WriteExpression]] | Writes an expression.
[[WriteMethod]] | Writes a method to the control.
[[ZOrder]] | Sets the z-order of the control.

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
[[InteractiveChange]] | Executed when the control is changed by the user.
[[KeyPress]] | Executed when a key is pressed.
[[LostFocus]] | Executed when a control loses focus.
[[MiddleClick]] | Executed on middle mouse click.
[[MouseDown]] | Executed when a mouse button is pressed.
[[MouseEnter]] | Executed when the user moves the mouse into the control.
[[MouseHover]] | Executed when the mouse hovers over the control.
[[MouseLeave]] | Executed when the user moves the mouse out of the control.
[[MouseMove]] | Executed when the mouse moves over the control.
[[MouseUp]] | Executed when a mouse button is released.
[[MouseWheel]] | Executed when the mouse wheel is scrolled.
[[ProgrammaticChange]] | Executed when the control is changed by code.
[[RightClick]] | Executed on right mouse click.
[[Valid]] | Executed when changed interactively.
[[VisibleChanged]] | Executed when visibility changes.
[[When]] | Executed to determine if the control can receive focus.

<br>

### Example

	
	*------------------------------------------
	* Label & Spinner for number of Children
	*------------------------------------------
	olbl=createobject("label")
	with olbl
	    .name="lblChildren"
	    .backstyle=0
	    .top=280
	    .left=15
	    .height=25
	    .width=75
	    .caption="Children:"
	    .visible=.T.
	endwith
	
	odrp=createobject("spinner")
	with odrp
	    .name="spnChildren"
	    .top=280
	    .left=80
	    .width=120
	    .spinnerhighvalue=10
	    .spinnerlowvalue=0
	    .keyboardhighvalue=100
	    .keyboardlowvalue=0
	    .increment=1
	    .value=0
	endwith

<br>

### Notes
A spinner control will only accept a numeric _Value_ but the _Text_ can display a mask for numeric values.<br>

<br>

### See Also
[[EditBox]]<br>
[[Label]]<br>
[[TextBox]]<br>
[[Class Reference]]<br>
[[Class Reference ‐ Page 2]]<br>
[[Class Reference ‐ Page 3]]<br>