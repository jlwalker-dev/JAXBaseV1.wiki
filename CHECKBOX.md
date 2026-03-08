### Remarks
A checkbox provides a way to create one or more items to select.<br><br>

Property | Data Type | Attributes | Default | Description
-- | -- | -- | -- | --
Alignment | Numeric |   | 3 | Specifies the alignment of the caption text.
Anchor | Numeric |   | 0 | Defines how the edges of the control are bound to the edges of the container.
Autosize | Logical |   | .F. | Specifies if the control can automatically resize to fit the text in the caption.
BackColor | Numeric |   | 16777215 | Integer value representing the RGB background color.
BackStyle | Numeric |   | 1 | Determines if the background is opaque (1) or transparent (0).
BaseClass | Character | P | checkbox | JAXBase class this control inherits from.
BorderColor | Numeric |   | 0 | Integer value representing the RGB border color.
BorderWidth | Numeric |   | 0 | Width of the border around the control.
Caption | Character |   |   | Holds the text that is displayed by this control.
Centered | Logical |   | .F. | Centers the caption text.
Class | Character | P | checkboxbox | Name of the class control is based upon.
ClassLibrary | Character | P |   | Indicates if the class is part of a class library.
Comment | Character |   |   | User-defined comment for the control.
ControlSource | Character |   |   | Binds the control to a data source.
CheckedPicture | Character |   |   | Picture to display when checked.
DisabledBackColor | Numeric | P | 15790320 | Background color when disabled.
DisabledForeColor | Numeric | P | 7171437 | Foreground color when disabled.
DisabledPicture | Character |   |   | Picture to display when disabled.
DownPicture | Character |   |   | Picture to display when pressed.
Enabled | Logical |   | .T. | Indicates if the control can respond to user events.
FontBold | Logical |   | .F. | .T. sets the control's font as bold.
FontCharSet | Numeric |   | 1 | Character set for the font.
FontCondense | Logical |   | .F. | Condenses the font.
FontItalic | Logical |   | .F. | .T. sets the control's font as italics.
FontName | Character |   |   | Name of font in use.
FontSize | Numeric |   | 0 | Size of font.
FontStrikeThrough | Logical |   | .F. | .T. sets the control's font as strikethrough.
FontUnderline | Logical |   | .F. | .T. sets the control's font as underline.
Height | Numeric |   | 21 | Height, in pixels.
Left | Numeric |   | 0 | Leftmost position of control in the parent.
Name | Character |   | text1 | Name of object.
OriginalValue |   |   |   | Original value of the control.
Parent | Object | R |   | Object to which the control is attached.
ParentClass | Character | P |   | Class of parent object.
Picture | Character |   |   | Picture to display.
PicturePosition | Numeric |   | 13 | Position of the picture relative to the caption.
ReadOnly | Logical |   | .F. | Prevents user interaction if .T.
RightToLeft | Logical |   | .F. | Displays text in right to left order.
SelectOnEntry | Logical |   | .F. | Selects text on entry.
SelectedBackColor | Numeric |   | 14120960 | Background color when selected.
SelectedForeColor | Numeric |   | 16777215 | Foreground color when selected.
SetOriginalWhen | Numeric |   | 0 | When to set the original value.
TabIndex | Numeric |   | 1 | This control's position in the tab order of controls.
TabStop | Logical |   | .T. | Indicates if this control can be reached via the TAB key.
Tag | Character |   |   | User-defined tag.
Top | Numeric |   | 0 | Topmost position of control in the parent.
ToolTipText | Character |   |   | Text for the tooltip.
UncheckedPicture | Character |   |   | Picture to display when unchecked.
Value | Numeric |   | 0 | Returns 1 if selected, 0 if not. If set as a logical value, returns same value as selected. When setting numeric value, any number between -0.01 and 0.01 (non-inclusive) is converted to zero (0) while all others are converted to one (1).

<br>

### Methods

Method | Description
-- | --
AddProperty | Adds a property to an object.
Drag | Starts a drag operation.
Move | Moves the control to a new position.
ReadExpression | Reads an expression.
ReadMethod | Reads a method.
Refresh | Repaints the control and updates any values.
ResetToDefault | Resets properties to default values.
SaveAsClass | Saves the object as a class.
SetToOriginalValue | Sets to the original value.
SetFocus | Sets focus to the control.
ShowWhatsThis | Shows what's this help.
WriteExpression | Writes an expression.
WriteMethod | Writes a method.
ZOrder | Sets the z-order of the control.

<br>

### Events

Event | Description
-- | --
Click | Executed when the user clicks on the control.
DblClick | Executed when the user double-clicks on the control.
Destroy | Executed before a control is released from memory.
DragDrop | Executed when a drag-drop operation completes.
DragOver | Executed during a drag operation over the control.
Error | Executed if an unhandled error occurs.
GotFocus | Executed when a control receives focus.
Init | Executed when a control is created.
InteractiveChange | Executed when the control is changed by the user.
KeyPress | Executed when a key is pressed.
LostFocus | Executed when a control loses focus.
MiddleClick | Executed on middle mouse click.
MouseDown | Executed when a mouse button is pressed.
MouseEnter | Executed when the user moves the mouse into the control.
MouseHover | Executed when the mouse hovers over the control.
MouseLeave | Executed when the user moves the mouse out of the control.
MouseMove | Executed when the mouse moves over the control.
MouseUp | Executed when a mouse button is released.
MouseWheel | Executed when the mouse wheel is scrolled.
ProgrammaticChange | Executed when the control is changed by code.
RangeHigh | Executed for range high.
RangeLow | Executed for range low.
RightClick | Executed on right mouse click.
UIEnable | Executed when UI is enabled.
Valid | Executed when changed interactively.
VisibleChanged | Executed when visibility changes.
When | Executed to determine if the control can receive focus.

<br>

### Notes
Checkboxes can be used independently or in groups for multiple selections.<br><br>

### See Also
[[Form]]<br>
[[Class Reference]]<br>