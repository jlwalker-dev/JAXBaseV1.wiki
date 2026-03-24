### Remarks


### Properties

Property | Data Type | Read Only | Description
-- | -- | -- | -- 
[[AError]] | Array | Y | Array of _ERROR class for errors captured by the ERROR event, if active.
[[Anchor]] | Numeric |   | Defines how the edges of the control are bound to the edges of the container
[[Autosize ]]| Logical |   | Specifies if the control will automatically trigger the resize event to fit around the position of the buttons.<br>Useful when adjusting _spacing_ or _buttonlayout_.<br>Manual button adjustments will not trigger the resize event.
[[BackColor]] | Numeric<br>or String |   | Integer value representing the RBG background color.  If a string, must be in r,g,b format.
BackStyle | | | |
[[BaseClass]] | Character | Y |  JAXBase class this control inherits from
[[ButtonCaptions]] | Character | | Sets up captions for buttons using a delimited string
[[ButtonCount]] | Numeric | | Number of buttons in the group (minimum allowed is 2).<br>You must enter a valid value into _buttoncount_ or _buttonnames_ when setting up the command group.
[[Buttonlayout]] | Numeric | |  0=Vertical<br>1=Horizontal (default)<br>2=Freeform
[[ButtonNames]] | Character | | Allows you to quickly set up the number of buttons and give them names using a delimited string
[[Class]] | Character | Y |  Name of the class control is based upon
[[ClassID]] | Character | Y | JAXBase object ID assigned at initialization
[[ClassLibrary]] | Character | Y | Indicates if the class is part of a class library
[[ControlCount]] | Numeric | Y |  Number of objects in the group.
[[Enabled]] | Logical |   | Indicates if the control can respond to user events
[[Height]] | Numeric |   | Height, in pixels
[[Left]] | Numeric |   | Leftmost position of control in the parent
[[Name]] | Character |  | Name of object
[[Objects]] | Object[] | Y | Collection of objects attached to the control
[[Parent]] | Object | Y | Object to which the control is attached
[[ParentClass]] | Character | Y | Class of parent object
[[RightToLeft]] | Logical |   | Displays text in right to left order if true (.T.)
[[Spacing]] | Numeric | | Number of pixels used to pad the buttons in the group. Altering this value affects the positioning and size of all buttons.
[[TabIndex]] | Numeric |  | This controls the tab order of controls
[[TabStop]] | Logical |  | Indicates if this control can be reached via the TAB key
[[Tag]] | Character | | 
[[Top]] | Numeric |  | Topmost position of control in the parent
[[ToolTipText]] | Character | | Allows you to quickly add short tooltip captions.
[[Visible]] | Logical |  | If .F. then this control is invisible
[[Width]] | Numeric |  | Width of control

<br><br>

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
By default, the height and width of the toolbuttons are calculated to fit into the toolbar based on the Height, Width, Spacing, and ButtonCount properties of the tool bar.<br>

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
	
	Register "commandbutton.png" As "CBtn"
	Register "commandgroup.png" As "CGrp"
	Register "checkbox.png" As "ChkBx"
	Register "combobox.png" As "CboBx"
	Register "container.png" As "Cntr"
	Register "editbox.png" As "EdtBx"
	Register "form.png" As "Frm"
	Register "grid.png" As "Grid"
	Register "image.png" As "Img"
	Register "label.png" As "Lbl"
	Register "line.png" As "Line"
	Register "listbox.png" As "LstBx"
	Register "menu.prg" As "Mnu"
	Register "optiongroup.png" As "OGrp"
	Register "pageframe.png" As "PgFrm"
	Register "pointer.png" As "Pntr"
	Register "shape.png" As "Shp"
	Register "spinner.png" As "Spnr"
	Register "textbox.png" As "TxtBx"
	Register "toolbar.png" As "TBar"
	Register "Video.png" As "Spnr"
	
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
	    .ButtonPictures="Pntr;*;Lbl;TxtBx;EdtBx;CBtn;CGrp;OGrp;ChkBx,CboBx;LstBx;Spnr;Grid;Img;PgFrm;Line;Shp;Cntr;*;Frm"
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