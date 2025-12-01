INPUTBOX(cInputPrompt [,cCaption [,cDefaultValue [,nTimeout [,cTimeoutValue [,cCancelValue]]]])


Status
Slated for Version 0.6

Remarks
Displays the modal dialog for input of a single string.

Parameters
cInputPrompt
Character expression to place above the input box as a prompt with 64 characters being the maximum length allowed.

cDialogCaption
Character expression to place in the caption of the dialog.

cDefaultValue
Character expression put into the input box.

nTimeout
Numeric expression given in milliseconds on how long to wait after the most recent keystroke before exiting the input box.

cTimeoutValue
Character expression to return if a timeout occurs (default is empty string).

cCancelValue
Character expression to return if the cancel button is pressed (default is empty string).


Example
* Demonstrate 
CLEAR ALL
CLOSE ALL
SET EXCLUSIVE ON
SET CONSOLE ON
ACTIVATE CONSOLE
CLEAR

? INPUTBOX("Your Text", "Enter Some Text", "Nothing Given", 15000, "Timed Out", "Canceled")


Return Value
Character

Note
The InputBox() dialog displays an edit box and the OK and CANCEL buttons.   The OK button returns the TRIM() value of what's in the input box while the cancel button returns the cCancelValue.

If the cInputPrompt is longer than 64 characters, it will be trimmed.

See Also
GETDATE() Function
GETDIRECTORY() Function
GETFILE() Function
GETTIME() Function
MESSAGEBOX() Function
