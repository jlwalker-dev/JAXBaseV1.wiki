### Remarks
The HTMLBOX is one of the primary ways of allowing the user to view HTML content.  It has limitations based on the native HTML viewer for the operating system<br>

<br>

### Properties
Property | Data Type | Read Only | Description
-- | -- | -- | -- 
[[AError]] | Array | Y | Array of _ERROR class for errors captured by the ERROR event, if active.
[[Anchor]] | Numeric | | Instructs JAXBase as to how the control is anchored to the parent control
[[BackStyle]] | Numeric | | Determines if the background is opaque (1) or transparent (0)
[[BaseClass]] | Character | Y | JAXBase class this control inherits from
[[BorderColor]] | Numeric | | Integer value representing the RGB border color
[[BorderStyle]] | Numeric |   | Value indicating the type of border
[[BorderWidth]] | Numeric | | Width of the border around the control.
[[Class]] | Character | Y |  Name of the class control is based upon
[[ClassID]] | Character | Y | JAXBase object ID assigned at initialization
[[ClassLibrary]] | Character | Y | Indicates if the class is part of a class library
[[Comment]] | Character |   | User-defined comment for the control.
[[ControlSource]] | Character |   | Binds the control to a data source
[[DisplyOnly]] | Logical | | When set to true (.T.), prevents execution of scripts, including JAVASCRIPT.
[[Enabled]] | Logical |   | Indicates if the form can respond to user events
[[Height]] | Numeric |   | Height in [[vpixels]]
[[Left]] | Numeric |   | Leftmost position of control in the display area
[[Margin]] | Numeric | | Specifies the spacing around the borders of the control
[[Name]] | Character |  | Name of control
[[Padding]] | Numeric | | Number of pixels used to pad between the border of the control and it's contents
[[Parent]] | Object | Y | Object to which the control is attached
[[ParentClass]] | Character | Y | Class of parent object
[[ReadOnly]] | Logical |   | When .T., the user cannot modify its contents
[[SelLength]] | Numeric | | Starting position of the selected text
[[SelStart]] | Numeric | | Length of the selected text
[[SelText]] | Numeric | | The text that has been selected
[[TabIndex]] | Numeric | | This control's position in the tab order of controls.
[[TabStop]] | Logical | | Indicates if this control can be reached via the TAB key.
[[Tag]] | Character | | User-defined tag
[[ToolTipText]] | Character | | Text for the tool tip.
[[Top]] | Numeric | | Topmost position of control in display area
[[Value]] | Character | | Returns the HTML content of the control.
[[Visible]] | Logical | | Indicates if the control is visible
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
[[Destroy]] | Executed before a control is released from memory.
[[Error]] | Executed if an unhandled error occurs.
[[GotFocus]] | Executed when a control receives focus.
[[Init]] | Executed when a control is created.
[[InteractiveChange]] | Executed when the control is changed by the user.
[[KeyPress]] | Executed when a key is pressed.
[[LostFocus]] | Executed when a control loses focus.
[[OnGet]] |
[[OnPost]] | 
[[ProgrammaticChange]] | Executed when the control is changed by code.
[[Valid]] | Executed when changed interactively.
[[VisibleChanged]] | Executed when visibility changes.
[[When]] | Executed to determine if the control can receive focus.

<br>

### Example

	* Simple HTMLBOX test
	oFrm=CreateObject("form")
	With oFrm
	    .AutoCenter=.T.
	    .Width=850
	    .Height=600
	    .Name="HTMLDemo"
	    .Caption="HTMLBox Demo"
	EndWith
	
	oHtm=CreateObject("htmlbox",[name="htmTest";url="";left=5;top=5;width=840;height=590;anchor=15;displayonly=.T.])
	oFrm.AddObject(oHtm)
	
	oFrm.Show
	oHtm.url=[https://github.com/jlwalker-dev/JAXBaseV1/wiki]
	oHtm.SetFocus
	Read Events 

<br>

### Notes
<br>


<br>

### See Also
[[EditBox]]<br>
[[Form]]<br>
[[HTTP]]<br>
[[Label]]<br>
[[Spinner]]<br>
[[TextBox]]<br>
[[Class Reference]]<br>
[[Class Reference ‐ Page 2]]<br>
[[Class Reference ‐ Page 3]]<br>



