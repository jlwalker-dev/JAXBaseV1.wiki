### Remarks


### Methods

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



### See Also
[[Toolbutton]]<br>
[[Class Reference]]