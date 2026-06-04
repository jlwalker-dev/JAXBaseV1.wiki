### Status
Full support slated for Version 2

_DRIVES is an object array that contains DRIVE objects which report on drive/volume/share information received from the operating system.  The array is updated automatically.<br>


Property | Data Type | Description
-- | -- | --
Free | Numeric | Remaining   free megabytes
DVSName | Character | Name of   device, volume, or share
Online | Logical | Online status
Removable | Logical | Removable   (network and removeable drives list as .T.)
Size | Numeric | Physical Size   in megabytes – 1 if less than 1 MB in size
Type | Numeric | Fixed,   Removable, Share, etc.

### Note
The _Drives environment array objects are read only

### See Also
[[Environment Objects and Arrays]]

