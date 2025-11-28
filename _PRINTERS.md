### Status
Full support slated for Version 2.0<br><br>

_Printers is an object array that holds _PRINTER class objects that provide information about all printers reported by the operating system.<br>

Column | Data Type | Description
-- | -- | --
Connection | Character | Connection   name, IP, or share
ConnectionType | Numeric | 0 –Unknown, 1   – Local, 2 – Network Share, 3 – Client
IsColor | Logical | .T. if a   color printer
Location | Character | Physical   location
Name | Character | Printer name
Manufacturer | Character | Printer   manufacturer
Model | Character | Model number
Online | Logical | .T. if   currently online
Tray | Array | Single   element array of logical values indicating if paper is out.   False (.F.)   means the tray has paper or is in an unknown state.
Width | Numeric | Width in   millimeters

<br>Each _PRINTERS element has the following methods.

Method | Description
-- | --
EjectPage | Eject a page
SendTest | Send a test page
GetQueue | Returns an array    of jobs in the printer queue
ManageQueue | Send a queue    command (Cancel, Clear, Restart)