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

	* Simple textbox test
	oFrm=CreateObject("form")
	With oFrm
	    .AutoCenter=.T.
	    .Width=850
	    .Height=600
	    .Name="TextBoxDemo"
	    .Caption="TextBox Demo"
	EndWith
	
	oLbl=CreateObject("label",[name="lblFirst";caption="First Name:";left=15;top=65;width=75;height=23])
	oFrm.AddObject(oLbl)
	
	oTxt=CreateObject("textbox",[name="txtFirst";left=100;top=65;width=200;height=27;format="!"])
	oTxt.WriteMethod("valid",[? "First:", this.value])
	oFrm.AddObject(oTxt)
	
	oLbl=CreateObject("label",[name="lblLast";caption="Last Name:";left=15;top=100;width=75;maxlength=30;height=23])
	oFrm.AddObject(oLbl)    
	
	oTxt=CreateObject("textbox",[name="txtLast";left=100;top=100;width=200;height=27;inputmask="!AAAAAAAAAAAAAAAAAAA"])
	oTxt.WriteMethod("valid",[? "Last:", this.value])
	oFrm.AddObject(oTxt)    
	
	oLbl=CreateObject("label",[name= "lblZip";caption="Zip Code:";left=15;top=250;width=75;height=23])
	oFrm.AddObject(oLbl)        
	
	oTxt=CreateObject("textbox",[name="txtZip";left=100;top=250;width=100;height=27;inputmask="99999-9999";format="R"])
	oTxt.WriteMethod("valid",[? "Zip:", this.value])
	oFrm.AddObject(oTxt)    

	oFrm.Show
	Read Events 

<br>

### Notes
Date and DateTime formatted data is validated before the _Valid_ method executes, and only when the @D or @T code is in the _Format_ property.<br>


<br>

### See Also
[[EditBox]]<br>
[[Form]]<br>
[[Label]]<br>
[[Spinner]]<br>
[[Class Reference]]<br>
[[Class Reference ‐ Page 2]]<br>
[[Class Reference ‐ Page 3]]<br>



