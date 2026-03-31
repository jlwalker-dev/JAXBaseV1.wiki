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
[[InputMask]] | Character | | Characters describing how to format input (see table below).<br> Example: 999-99-999 or yyyyMMdd HH:mm:ss<br>The input mask length must match the length of the maximum length allowed
[[InputMaskFillChar]] | Character | | A single character that is used to left fill masked input.
[[InputMaskSkip]] | Logical | | Indicates if the input mask characters can be skipped when you hit a dash, slash, or period.
[[Left]] | Numeric |   | Leftmost position of control in the display area
[[Margin]] | Numeric | | Specifies the spacing around the borders of the control
[[MaxLength]] | Numeric | | Maximum number of characters allowed
[[Name]] | Character |  | Name of control
[[NullDisplay]] | Character | | Text displayed for null values
[[Parent]] | Object | Y | Object to which the control is attached
[[ParentClass]] | Character | Y | Class of parent object
[[PasswordChar]] | Character | | Mask character to obfuscate the display of the text
[[ReadOnly]] | Logical |   | When .T., the user cannot modify its contents
[[RightToLeft]] | Logical |  | Scale Factor between Text and Graphic user interfaces
[[SelLength]] | Numeric | |
[[SelStart]] | Numeric | |
[[SelText]] | Numeric | |
[[SelectOnEntry]] | Logical | | Specifies if the contents of the control should be selected when the control receives focus
[[SelectedBackColor]] | Numeric<br>or Character | | Background color when selected.
[[SelectedForeColor]] | Numeric<br>or Character | | Foreground color when selected.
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

_**Format Codes**_<br>
Code | Return Type | Description
 -- | -- | --
**Specifies type** | |
@D | Date      | Default mask is MM/dd/yyyy
@T | DateTime  | Default mask is MM/dd/yyyy HH:mm:ss (24 hour time)
@L | Logical   | Accepts only .T. or .F. as values and display
@B | Logical   | Accepts T,F as input and display
@Y | Logical   | Accepts Y,N as input and display
@N | Numeric   | Numeric input, including negative numbers with the default mask of 999999.99
@E | Character | Simple email validation
  | |
**Action Codes** | |
K | | Selects all text when control receives focus
! | Character | Captialize all letters regardless of input mask
P | Character | Proper case - first character of string and first character after a space are capitalized.
T | Character | Trim spaces
R | Character | When the data is text, the _Value_ property returns the contents minus mask characters (comma, underscore, dash, and $)
Z | Numeric or Character | If the value is a legal numeric value that resolves to 0, then replace the value with an empty string when focus is lost
<br>

_**InputMask Characters**_<br>

Type | Description
 -- | -- 
 | **All Data**  
 | ! | Capitalize letters, but allow any other character
 | ^ | Capitalize letters, only allow letters
 | A | Letters only
 | 9 | Digits only
 | # | Any displayable ASCII character allowed
 | . | Decimal point.
 | , | Comma which can take the place of decimal for numeric or act as a thousand separator
 | - | Masking character for text, date, and datetime formats <br>like 999-99-9999, #-999, or 9999-99-99 99:99:99
 | / | Masking character for text, date, and datetime formats <br>like 9999/99/99 or 9999/99/99 99:99:99

<br>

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
	
	oTxt=CreateObject("textbox",[name="txtLast";left=100;top=100;width=200;height=27;inputmask="!AAAAAAAAAAAAAAAAAAAA"])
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
Date and DateTime formatted data is validated before the _Valid_ method executes, and only when the D or T code is in the _Format_ property.<br>


<br>

### See Also
[[EditBox]]<br>
[[Label]]<br>
[[Spinner]]<br>
[[Class Reference]]



