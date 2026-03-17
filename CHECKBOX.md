### Remarks
A checkbox provides a way to create one or more items to select.<br><br>

Property | Data Type | Read Only| Description
-- | -- | -- | -- 
[[Alignment]] | Numeric | | Specifies the alignment of the caption text.
[[Anchor]] | Numeric | | Defines how the edges of the control are bound to the edges of the container.
[[Autosize]] | Logical | | Specifies if the control can automatically resize to fit the text in the caption.
[[BackColor]] | Numeric | | Integer value representing the RGB background color.
[[BackStyle]] | Numeric | | Determines if the background is opaque (1) or transparent (0).
[[BaseClass]] | Character | Y | JAXBase class this control inherits from.
[[BorderColor]] | Numeric | | Integer value representing the RGB border color.
[[BorderWidth]] | Numeric | | Width of the border around the control.
[[Caption]] | Character |   | Holds the text that is displayed by this control.
[[Centered]] | Logical |   | Centers the caption text.
[[Class]] | Character | Y | Name of the class control is based upon.
[[ClassLibrary]] | Character | Y | Indicates if the class is part of a class library.
[[Comment]] | Character |   | User-defined comment for the control.
[[ControlSource]] | Character |   | Binds the control to a data source.
[[CheckedPicture]] | Character |  | Picture to display when checked.
[[DisabledBackColor]] | Numeric | Y | Background color when disabled.
[[DisabledForeColor]] | Numeric | Y | Foreground color when disabled.
[[DisabledPicture]] | Character |   | Picture to display when disabled.
[[DownPicture]] | Character |   | Picture to display when pressed.
[[Enabled]] | Logical |   | Indicates if the control can respond to user events.
[[FontBold]] | Logical |   | .T. sets the control's font as bold.
[[FontCharSet]] | Numeric | | Character set for the font.
[[FontCondense]] | Logical |  | Condenses the font.
[[FontItalic]] | Logical |   | .T. sets the control's font as italics.
[[FontName]] | Character |   | Name of font in use.
[[FontSize]] | Numeric |   | Size of font.
[[Height]] | Numeric |   | Height, in pixels.
[[Left]] | Numeric |   | Leftmost position of control in the parent.
[[Name]] | Character |   | Name of object.
[[OriginalValue]] | Y  |   | Original value of the control.
[[Parent]] | Object | Y | Object to which the control is attached.
[[ParentClass]] | Character | Y | Class of parent object.
[[Picture]] | Character |   | Picture to display.
[[PicturePosition]] | Numeric |   | Position of the picture relative to the caption.
[[ReadOnly]] | Logical |   | Prevents user interaction if .T.
[[RightToLeft]] | Logical |   | Displays text in right to left order.
[[SelectOnEntry]] | Logical |  | Selects text on entry.
[[SelectedBackColor]] | Numeric | | Background color when selected.
[[SelectedForeColor]] | Numeric | | Foreground color when selected.
[[SetOriginalWhen]] | Numeric | | When to set the original value.
[[TabIndex]] | Numeric |   | This control's position in the tab order of controls.
[[TabStop]] | Logical |   | Indicates if this control can be reached via the TAB key.
[[Tag]] | Character |   | User-defined tag.
[[Top]] | Numeric |   | Topmost position of control in the parent.
[[ToolTipText]] | Character |   | Text for the tooltip.
[[UncheckedPicture]] | Character |   | Picture to display when unchecked.
[[Value]] | Numeric |   | Returns 1 if selected, 0 if not. If set as a logical value, returns same value as selected. When setting numeric value, any number between -0.01 and 0.01 (non-inclusive) is converted to zero (0) while all others are converted to one (1).
[[Width]] | Numeric |   | 150 | Width of form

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
[[SetToOriginalValue]] | Sets to the original value.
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
[[RangeHigh]] | Executed for range high.
[[RangeLow]] | Executed for range low.
[[RightClick]] | Executed on right mouse click.
[[Valid]] | Executed when changed interactively.
[[VisibleChanged]] | Executed when visibility changes.
[[When]] | Executed to determine if the control can receive focus.

<br>

### Notes
Checkboxes can be used independently or in groups for multiple selections.<br><br>

### See Also
[[Form]]<br>
[[Class Reference]]<br>