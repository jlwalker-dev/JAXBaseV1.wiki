MESSAGEBOX(cMessage [,nDialogBoxType [,cCaption [,nTimeout]]])


Remarks
Displays a user-defined dialog box.

Parameters
cMessage

nDialogBoxType
Based on the following tables, the value of nDialogBoxType specifies the following.

Value | Dialog   box buttons
-- | --
0 | OK button only
1 | OK and Cancel buttons
2 | Abort, Retry, and Ignore buttons
3 | Yes, No, and Cancel buttons
4 | Yes and No buttons
5 | Retry and Cancel buttons


Value | Icon   to Display
-- | --
16 | Stop Sign
32 | Question Mark
48 | Exclamation Point
64 | Information Icon


Value | Default   Button
-- | --
0 | First button
256 | Second button
512 | Third button

cCaption
Character expression to place in the Dialog caption.

nTimeout
Numeric value of number of milliseconds to wait for a key before closing the dialog.


 
Example
* Demonstrate MESSAGEBOX()
CLEAR ALL
CLOSE ALL
SET EXCLUSIVE ON
SET CONSOLE ON
ACTIVATE CONSOLE
CLEAR

MESSAGEBOX("Press the OK button!",0+48,"Example",15000)


Return Value
Numeric value based on the button selected.  Escaping out or click the close icon (X) is the same has hitting the Cancel button.


Value | Button
-- | --
1 | OK
2 | Cancel
3 | Abort
4 | Retry
5 | Ignore
6 | Yes
7 | No


Note
MESSAGEBOX() requires you to use the parameters in order.  If you want to set a timeout, you need to give a value for all the other parameters before it.

Setting nTimeout to 0 (default) means the dialog will wait until a button is pressed or the user performs an action that closes the dialog.

See Also
WAIT Command
INPUTBOX() Function
