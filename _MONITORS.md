### Status
Full support slated for Version 2.0<br><br>

_MONITORS is an array of MONITOR objects which provide information on connected monitors reported by the operating system.  Each monitor is represented by a separate element in the array.<br>

Each element is updated when a change to the monitor properties it represents is detected.<br>

Each MONITOR object is as follows and all properties are read-only.<br>

Property | Data Type | Description
-- | -- | --
ColorDepth | Numeric | Bits of color   1=monochrome, 4=16 colors, etc.
Height | Numeric | Number of   pixel rows
ID | Character | Eight-character   session ID
Order | Numeric | Based on the   monitor virtual order chart below.
ScreenSaver | Logical | .T. if   monitor appears to be in screen saver mode
Width |   | Number of   pixel columns


### Note
The _MONITORS environment objects are read only.
