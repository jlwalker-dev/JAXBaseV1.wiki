GETPICT([cFileExtensions][, cFileNameCaption [,cOpenButtonCaption [,cPath]]] )

### Remarks
Displays the Open Picture dialog box and returns the name of the picture chosen.  The dialog contains an area that allows you to view a thumbnail of the image.<br>

<br>

### Parameters
**cFileExtensions**<br>
Character expression with list of comma or semicolon delimited extensions.<br>

**cFileNameCaption**<br>
Character expression to display in the File Name label.<br>

**cOpenButtonCaption**<br>
Character expression to display in the Open Button's caption.<br>

**cPath**<br>
Path location to start the search.  If blank, the default folder is used.<br>

<br>

### Example

	* Demonstrate GETPICT()
	CLEAR ALL
	CLOSE ALL
	SET EXCLUSIVE ON
	SET CONSOLE ON
	ACTIVATE CONSOLE
	CLEAR
	
	SET DEFAULT TO (_JAXFolder+"GRAPHICS")
	? GETPICT("BMP,JPG,PNG","Select","Select")


<br>

### Return Value
Character<br>

 
<br>

### Note
Returns the absolute file path of the selected picture unless the CANCEL button is clicked or the dialog is exited with the close control, then an empty character string is returned. <br>

cFileExtensions simply filters the directory listing, but can be overridden by the user if they enter a file skeleton in the edit box and hit the ENTER key.<br>

No file type validation is performed by GETPICT().<br>

<br>

### See Also
[[GETFILE()]] Function<br>
[[LOCFILE()]] Function<br>
[[PUTFILE()]] Function<br>
