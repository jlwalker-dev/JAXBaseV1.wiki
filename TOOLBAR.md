### Remarks
A tool bar creates a graphical menu like structure for quickly selecting an option or navigating an application, bypassing the need to search through a menu.<br>

<br>

### Properties
Property | Data Type | Read Only | Description
-- | -- | -- | -- 
[[AError]] | Array | Y | Array of _ERROR class for errors captured by the ERROR event, if active
[[ActiveControl]] | Object | Y | Direct reference to the current active control
[[Anchor]] | Numeric |   | Defines how the edges of the control are bound to the edges of the container
[[BackColor]] | Numeric<br>or String |   | Integer value representing the RBG background color.  If a string, must be in r,g,b format
[[BackStyle]] | N | | Setting the value to 0 causes the control's background to be transparent while setting to 1 makes it opaque
[[BaseClass]] | Character | Y |  JAXBase class this control inherits from
[[BorderColor]] | Color | | Sets the color of the border (default is black 0,0,0)
[[BorderWidth]] | Numeric | | Sets the width of the border for a control
[[ButtonCount]] | Numeric | | Number of buttons in the group (minimum allowed is 2).<br>You must enter a valid value into _buttoncount_ or _buttonnames_ when setting up the command group
[[Buttonlayout]] | Numeric | |  0=Vertical<br>1=Horizontal (default)<br>2=Freeform
[[ButtonNames]] | Character | | Allows you to quickly set up the number of buttons and give them names using a delimited string
[[ButtonPictures]] | Character | | Allows you to quickly set up the pictures for each button in the group
[[ButtonToolTips]] | Character | | Quickly set up tool tip text for the buttons in the control
[[Class]] | Character | Y |  Name of the class control is based upon
[[ClassID]] | Character | Y | JAXBase object ID assigned at initialization
[[ClassLibrary]] | Character | Y | Indicates if the class is part of a class library
[[Comment]] | | | User-defined comment for the control
[[ControlCount]] | Numeric | Y |  Number of objects in the group.
[[Enabled]] | Logical |   | Indicates if the control can respond to user events
[[Forecolor]] | | | Sets the foreground color which can be inherited or used by child controls
[[Height]] | Numeric |   | Height, in vpixels
[[Left]] | Numeric |   | Leftmost position of control in the parent
[[Name]] | Character |  | Name of object
[[Objects]] | Object[] | Y | Collection of objects attached to the control
[[Parent]] | Object | Y | Object to which the control is attached
[[ParentClass]] | Character | Y | Class of parent object
[[Spacing]] | Numeric | | Number of pixels used to pad the buttons in the group. Altering this value affects the positioning and size of all buttons.
[[TabIndex]] | Numeric |  | This controls the tab order of controls
[[TabStop]] | Logical |  | Indicates if this control can be reached via the TAB key
[[Tag]] | Character | | User defined tag, similar to comment.
[[Top]] | Numeric |  | Topmost position of control in the parent
[[ToolTipText]] | Character | | Allows you to quickly add short tooltip captions.
[[Value]] | N | | Value indicating which button was pressed
[[Visible]] | Logical |  | If .F. then this control is invisible
[[Width]] | Numeric |  | Width of control

<br><br>

### Methods
Method | Description
-- | --
[[AddProperty]] | Adds a property to the control.
[[AddObject]] | Allows you to add an object to the control
[[Move]] | Moves the control to a new position.
[[ReadExpression]] | Used to read an expression as shown on the property sheet of an editor.
[[ReadMethod]] | Used to read the source code of a method. Typically, used by an editor application.
[[Refresh]] | Repaints the control and updates any values.
[[RemoveObject]] | Removes object from the control
[[ResetToDefault]] | Resets properties to default value of the control.
[[SaveAsClass]] | Saves the object as a class.
[[SetFocus]] | Sets focus to the control.
[[SetAll]] | Sets a specific property in all child objects to a value
[[SetToOriginalValue]] | Sets the value property to its original state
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
[[Valid]] | Executed when changed interactively.
[[VisibleChanged]] | Executed when visibility changes.
[[When]] | Executed to determine if the control can receive focus.


<br><br>

### Notes
In VFP, the toolbar more like a form withy properties controlbox, HWnd, ScaleMode, etc.  However, in JAXBase a toolbar is more like a container that limits child objects to the ToolButton base class.<br>

By default, the height and width of the ToolButtons are calculated to fit into the toolbar based on the Height, Width, Spacing, and ButtonCount properties of the toolbar.<br>

The ADDOBJECT method will only allow you to add objects with a base class of ToolButton.<br>

The button's click event will send its position value to the ToolBar value property.  You can override this behavior by overwriting the click event of each button in the command group.<br>

_ButtonCaptions_ provides a way to quickly enable/disable buttons by specifying a semicolon delimited list.
* Captions starting with "+" will enable a disabled button
* Captions starting with "-" will make the button disabled
* _ButtonCaptions_ is not destructive, meaning you can specify new button captions at any time

_ButtonNames_ provides a way to quickly name buttons by specifying a comma or semicolon delimited list
* By default, a button in a command group is named ButtonX where x is the order it was created
* A blank name entry will not rename the associated button
* If you do not specify enough names in the list, the remaining buttons are left unchanged<br>

_ButtonPictures_ provides a way to quickly assign pictures by specifying a comma or semicolon delimited list
* _ButtonPictures_ is not destructive.  If you do not specify enough names in the list, the remaining buttons are left unchanged
* If the picture is blank, the current picture is untouched
* If the picture is "-", the picture is removed and the border is set to 0, effectively making a separator

<br><br>

### Example

	* A form's width & height property is the size of
	* the client area, where controls are displayed.
	* The actual height and width are greater than
	* the height and width property values
	oFrm=CreateObject("form")
	With oFrm
	    .AutoCenter=.T.
	    .BorderWidth=4
	    .BorderColor="0,0,255"
	    .Width=850
	    .Height=600
	    .Name="ToolTime"
	    .Caption="Tool Bar Demo"
	EndWith
	
	oLbl=CreateObject("label",[name="lblTest";caption="waiting...";left=10;top=75;width=150;height=30;backstyle=0])
	oFrm.AddObject(oLbl)
	
	If OS()="WINDOWS"
	    Set Path To ("c:\jax\graphics\icons\toolbar\controls\")
	Else
	    Set Path To ("/home/jax/graphics/icons/toolbar/controls")
	EndIf
	
	* Register the image and use the stem for the image name
	Register "pointer.png"
	Register "label.png"
	Register "textbox.png"
	Register "editbox.png"
	Register "commandbutton.png"
	Register "commandgroup.png"
	Register "optiongroup.png"
	Register "checkbox.png"
	Register "combobox.png"
	Register "listbox.png"
	Register "spinner.png"
	Register "grid.png"
	Register "image.png"
	Register "pageframe.png"
	Register "line.png"
	Register "shape.png"
	Register "container.png"
	Register "form.png"
	
	oTBar=CreateObject("toolbar")
	With oTBar
	    .Name="tbrMain"
	    .Backcolor="250,250,250"
	    .BorderWidth=2
	    .ButtonLayout=1
	    .Height=40
	    .Width=oFrm.Width
	    .Left=0
	    .Top=0
	    .ButtonCount=20
	    .ButtonPictures="pointer;*;label;textbox;editbox;commandbutton;commandgroup;optiongroup;";
	        +"checkbox;combobox;listbox;spinner;grid;image;pageframe;line;shape;container;*;form"
	
	    .WriteMethod("mouseenter","this.setfocus")
	    .WriteMethod("click",[oFrm.lblTest.Caption="Button"+transform(this.Value)])
	    .Visible=.T.
	EndWith
	
	oFrm.AddObject(oTBar)
	oFrm.Show
	
	Read Events
	

<br><br>

### See Also
[[Toolbutton]]<br>
[[Class Reference]]