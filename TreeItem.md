### Status
Can be tested, but some properties, methods, and events are not yet functional.<br>

<br>

### Remarks
Used to create a tree item that for adding to a tree class.<br>

<br>

### Properties
Property | Data Type | Read Only | Description
-- | -- | -- | -- 
[[AError]] | Array | Y | Array of _ERROR class for errors captured by the ERROR event, if active.
[[BackColor]] | Numeric<br>or String |   | Integer value representing the RBG background color.  If a string, must be in r,g,b format.
[[BackStyle]] | N | | Setting the value to 0 causes the control's background to be transparent while setting to 1 makes it opaque
[[BaseClass]] | Character | Y |  JAXBase class this control inherits from
[[Caption]] | Character | | Text displayed in the control
[[Class]] | Character | Y |  Name of the class control is based upon
[[ClassID]] | Character | Y | JAXBase object ID assigned at initialization
[[ClassLibrary]] | Character | Y | Indicates if the class is part of a class library
[[ControlCount]] | Numeric | Y |  Number of objects in the group.
[[Enabled]] | Logical |   | Indicates if the control can respond to user events
[[FontBold]] | Logical |   | .T. sets the control's font as bold
[[FontItalic]] | Logical |   | .T. sets the control's font as italics
[[FontName]] | Character |   | Name of font to use
[[FontSize]] | Numeric |   | Size of font
[[Icon]] | Character |   | File name of icon placed to left of caption
[[Name]] | Character |  | Name of object
[[Objects]] | Object[] | Y | Collection of objects attached to the control
[[Parent]] | Object | Y | Object to which the control is attached
[[ParentClass]] | Character | Y | Class of parent object
[[RightToLeft]] | | |
[[Tag]] | Character | | 
[[ToolTipText]] | Character | | Used to add tooltip captions.
[[Visible]] | Logical |  | If .F. then this control is invisible

<br>

### Methods
Method | Description
-- | --
[[AddProperty]] | Adds a property to the control.
[[AddObject]] | Allows you to add an object to the control
[[Move]] | Moves the control to a new position.
[[ReadExpression]] | Used to read an expression as shown on the property sheet of an editor.
[[ReadMethod]] | Used to read the source code of a method. Typically, used by an editor application.
[[Refresh]] | Repaints the control and updates any values.
[[Release]] | Causes the control to be closed and released from memory
[[RemoveObject]] | Removes object from the control
[[ResetToDefault]] | Resets properties to default value of the control.
[[SaveAsClass]] | Saves the object as a class.
[[SetFocus]] | Sets focus to the control.
[[Show]] | Causes the control to be displayed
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
[[Load]] | Executed before the control is initialized
[[LostFocus]] | Executed when a control loses focus.
[[MiddleClick]] | Executed on middle mouse click.
[[MouseDown]] | Executed when a mouse button is pressed.
[[MouseEnter]] | Executed when the user moves the mouse into the control.
[[MouseHover]] | Executed when the mouse hovers over the control.
[[MouseLeave]] | Executed when the user moves the mouse out of the control.
[[MouseMove]] | Executed when the mouse moves over the control.
[[MouseUp]] | Executed when a mouse button is released.
[[MouseWheel]] | Executed when the mouse wheel is scrolled.
[[Moved]] | Executed when a control is moved
[[RightClick]] | Executed on right mouse click.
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
	octrl2.writemethod("click","do menuclick with 'saveas'")
	omitem.AddObject(octrl2)
	
	* Exit
	octrl2=createobject("menuitem",[Caption="Exit";Name="mni_Exit"])
	octrl2.writemethod("click","do menuclick with 'exit'")
	omitem.AddObject(octrl2)
	omenu.AddObject(omitem)
	
	* Menu - Edit
	omitem=createobject("menuitem",Caption="Edit";Name="mni_Edit"])
	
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
A treeitem can only have a treeitem or tree as a parent.  Attempting to attach a menu item to any other object will raise an error.

<br>

### See Also
[[Tree]]<br>
[[Class Reference]]<br>
