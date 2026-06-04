### Status
Can be tested, but some properties, methods, and events are not yet functional.<br>

<br>

### Remarks
Used to create a visual tree hierarchy that can be placed on a form, container, or page.<br>

<br>

### Properties
Property | Data Type | Read Only | Description
-- | -- | -- | -- 
[[AError]] | Array | Y | Array of _ERROR class for errors captured by the ERROR event, if active.
[[Anchor]] | Numeric |   | Defines how the edges of the control are bound to the edges of the container
[[Autosize]] | | |
[[BackColor]] | Numeric<br>or String |   | Integer value representing the RBG background color.  If a string, must be in r,g,b format.
[[BackStyle]] | N | | Setting the value to 0 causes the control's background to be transparent while setting to 1 makes it opaque
[[BaseClass]] | Character | Y |  JAXBase class this control inherits from
[[BorderColor]] | Color | | Specifies the color of the border.  Default is 255,255,255
[[BorderStyle]] | Numeric | | Specifies the style of line making up the border
[[BorderWidth]] | Numeric | | Specifies the width of the border to place around the barcode image.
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
[[RightToLeft]] | | |
[[TabIndex]] | Numeric |  | This controls the tab order of controls
[[TabStop]] | Logical |  | Indicates if this control can be reached via the TAB key
[[Tag]] | Character | | 
[[ToolTipText]] | Character | | Allows you to quickly add short tooltip captions.
[[Top]] | Numeric |  | Topmost position of control in the parent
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
[[SaveAsClass]] | Saves the object as a class.
[[SetAll]] | Sets a specific property in all child objects to a value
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
[[Resize]] | Executed when the control's size is altered.
[[RightClick]] | Executed on right mouse click.
[[Valid]] | Executed when changed interactively.
[[VisibleChanged]] | Executed when visibility changes.
[[When]] | Executed to determine if the control can receive focus.

<br>

### Example

	
	* Create a simple menu for an editor
	
	* Menu container
	omenu=createobject("menu",[Name="mnuMain";Top=0;Left=0;Height=23;Width=100])
	omenu.writemethod("mouseenter","this.setfocus")
	
	* Menu - File
	omitem=createobject("menuitem",[Caption="File";Name="mni_File"])
	
	* New
	octrl2=createobject("menuitem",[Caption="New";Name="mni_New"])
	octrl2.writemethod("click","do menuclick with 'new'")
	omitem.AddObject(octrl2)
	
	* Save
	octrl2=createobject("menuitem",[Caption="Save";Name="mni_Save"])
	octrl2.writemethod("click","do menuclick with 'save'")
	omitem.AddObject(octrl2)
	
	* Save As
	octrl2=createobject("menuitem",[Caption="Save As";Name="mni_SaveAs"])
	octrl.writemethod("click","do menuclick with 'saveas'")
	omitem.AddObject(octrl2)
	
	* Exit
	octrl2=createobject("menuitem",[Caption="Exit";Name="mni_Exit"])
	octrl.writemethod("click","do menuclick with 'exit'")
	omitem.AddObject(octrl2)
	omenu.AddObject(omitem)
	
	* Menu - Edit
	omitem=createobject("menuitem",Caption="Edit";Name="mni_Edit")
	
	* Copy
	octrl2=createobject("menuitem",[Caption="Copy";Name="mni_Copy"])
	octrl2.writemethod("click","do menuclick with 'copy'")
	omitem.AddObject(octrl2)
	
	* Cut
	octrl2=createobject("menuitem",[Caption="Cut";Name="mni_Cut"])
	octrl2.writemethod("click","do menuclick with 'cut'")
	omitem.AddObject(octrl2)
	
	* Paste
	octrl2=createobject("menuitem",[Caption="Paste";Name="mni_Paste"])
	octrl2.writemethod("click","do menuclick with 'paste'")
	omitem.AddObject(octrl2)
	omenu.AddObject(omitem)
	

<br>

### Notes

<br>

### See Also
[[Container]]<br>
[[Form]]<br>
[[TreeItem]]<br>
[[PageFame]]<br>
[[Class Reference]]<br>
