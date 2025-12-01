GETPICT([cFileExtensions][, cFileNameCaption[[,cOpenButtonCaption])


Status
Slated for Version 0.6

Remarks
Displays the Open Picture dialog box and returns the name of the picture chosen.

Parameters
cFileExtensions
Character expression with list of comma or semicolon delimited extensions.

cFileNameCaption
Character expression to display in the File Name label.

cOpenButtonCaption
Character expression to display in the Open Button's caption.

Example
* Demonstrate GETPICT()
CLEAR ALL
CLOSE ALL
SET EXCLUSIVE ON
SET CONSOLE ON
ACTIVATE CONSOLE
CLEAR

SET DEFAULT TO (_JAXFolder+"GRAPHICS")
? GETPICT("BMP,JPG,PNG","Select","Select")


Return Value
Character

 
Note
Returns the absolute file path of the selected picture unless the CANCEL button is clicked or the dialog is exited with the close control, then an empty character string is returned. 

cFileExtensions simply filters the directory listing, but can be overridden by the user if they enter a file skeleton in the edit box and hit the ENTER key.

No file type validation is performed by GETPICT().

See Also
GETFILE() Function
LOCFILE() Function
PUTFILE() Function
