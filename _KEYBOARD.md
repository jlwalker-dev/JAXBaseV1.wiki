The _KEYBOARD class is constantly updated by a background thread, providing information on the current keyboard status.<br>


Property | Data Type | Description
-- | -- | --
KeyCount | Numeric | Number of   keys on the keyboard
FKeyCount | Numeric | Number of   function keys (F1 – Fx)
LastKey | Numeric | Value of last   key pressed or 0
CurrentKey | Numeric | Current key   that is down (0 if none are currently pressed down)
Shift | Logical | .T. if Shift   key is down
LeftAlt | Logical | .T. if Left   Alt key is down
RightAlt | Logical | .T. if Right   Alt key is down
Ctrl | Logical | .T. if   Control key is down
Fn | Logical | .T. if Fn   (function) key is held down
CapsLock | Logical | .T. if caps   lock is set
InsMode | Logical | .T. if insert   mode is set
NumLock | Logical | .T. if number   lock mode is set (arrows do not work)
ScrollLock | Logical | .T. if scroll   lock is set
Queue | Numeric | Length of   queue
Next | Numeric | Next key at   top of queue – remove using INKEY() or CLEAR command

<br>

### See Also
[[Environment Objects and Arrays]]
