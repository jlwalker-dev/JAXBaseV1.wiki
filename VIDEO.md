### Remarks
Provides a way to play a video with sound.

## Properties

Property | Data Type | Read Only | Description
-- | -- | -- | -- 
[[AError]] | Array | Y | Array containing errors captured by the ERROR event.
[[Anchor]] | Numeric | | Defines how the edges of the control are bound to the edges of the container.
[[BaseClass]] | Character | Y | JAXBase class this control inherits from
[[BitRate]] | Numeric | Y | Audio bit rate of loaded media
[[BorderColor]] | Numeric<br>or Character | | Integer value representing the RGB border color.
[[BorderStyle]] | Numeric | | Integer value representing border style.
[[BorderWidth]] | Numeric | | Width of the border around the control.
[[Class]] | Character | Y | Name of the class control is based upon
[[ClassID]] | Character | Y | JAXBase object ID assigned at initialization
[[ClassLibrary]] | Character | Y | Indicates if the class is part of a class library
[[Comment]] | Character |   | User-defined comment for the control.
[[Duration]] | Numeric |   | Duration of video clip in seconds
[[FrameRate]] | Numeric | Y  | Loaded media's number of frames per second
[[Height]] | Numeric |   | Name of sound file
[[Left]] | Numeric |   | Leftmost position of control in the parent.
[[Location]] | Numeric | | Current location, in seconds
[[Loop]] | Logical | | If set to true (.T.), the video will automatically replay after it ends.
[[Name]] | Character |   | Name of object.
[[Parent]] | Object | Y | Object to which the control is attached.
[[ParentClass]] | Character | Y | Class of parent object.
[[PlayRate]] | Numeric | | Rate at which to play the video<br>-4 to -1 for reverse 4x to 1x<br>1 to 4 for forward 1x to 4x
[[SoundLevel]] | Numeric | | Percentage of original sound level (0 - 200)
[[Status]] | Numeric | | Sets or returns the video play mode<br>0 - Stop<br>1 - Play<br>2 - Pause
[[TabIndex]] | Numeric |   | This control's position in the tab order of controls.
[[TabStop]] | Logical |   | Indicates if this control can be reached via the TAB key.
[[Tag]] | Character |   | 
[[ToolTipText]] | Character |   | Text for the tool tip.
[[Top]] | Numeric |   | Topmost position of control in the parent.
[[PlayRate]] | Numeric | | Speed at which the video is played.  Range is -4 to 4 with negative numbers playing the video in reverse.
[[Video]] | Character |   | Name of video file
[[Visible]] | Logical | | .F. hides the control
[[Width]] | Numeric |   |     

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
[[SaveAudio]] | Copies audio track as an MP3
[[SaveVideo]] | Copies video and audio track as an MP4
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
[[Init]] | Executed when a control is created.
[[GotFocus]] | Executed when a control receives focus.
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
[[StatusChanged]] | Executed when the video status changes
[[VisibleChanged]] | Executed when visibility changes.
[[When]] | Executed to determine if the control can receive focus.

<br>

### Notes
The _Video_ property will accept a media name (obtained via REGISTER VIDEO), a valid file name, or a web address of a video clip.<b>

<br>

### See Also
[[REGISTER]] command<br>
[[Sound]]<br>
[[Class Reference]]<br>