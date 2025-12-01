GETFILE([cFileExtensions] [,cText [,cOpenButtonCaption [,nButtonType [,cCaption]]]])

Status
Slated for Version 0.6

Remarks
Displays the Open File dialog box.

Parameters
cFileExtensions
Character expression with list of comma or semicolon delimited extensions.

cText
Character expression to display in the File Name label.

cOpenButtonCaption
Character expression to display in the Open Button's caption.

nButtonType

Value | Buttons Displayed
-- | --
0 or omitted | OK, Cancel
1 | OK, New, Cancel
2 | OK, None, Cancel

cCaption
Character expression to display as the dialog caption.

Example
* Demonstrate GETFILE()
CLEAR ALL
CLOSE ALL
SET EXCLUSIVE ON
SET CONSOLE ON
ACTIVATE CONSOLE
CLEAR

? GETFILE("dbf,idx","Select",2,"Please select a file")


Return Value
Character

 
Note
GETFILE() returns the string Untitled is the New or None buttons are Clicked and returns an empty character string if the Cancel button is clicked.

See Also
FULLPATH() Function
GETDIR() Function
GETPICT() Function
LOCFILE() Function
PUTFILE() Function
