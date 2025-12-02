GETFILE([cFileExtensions] [,cText [,cOpenButtonCaption [,nButtonType [,cCaption]]]])<br>


### Remarks
Displays the Open File dialog box.<br><br>

### Parameters
**cFileExtensions**<br>
Character expression with list of comma or semicolon delimited extensions.<br>

**cText**<br>
Character expression to display in the File Name label.<br>

**cOpenButtonCaption**<br>
Character expression to display in the Open Button's caption.<br>

**nButtonType**<br>

Value | Buttons Displayed
-- | --
0 or omitted | OK, Cancel
1 | OK, New, Cancel
2 | OK, None, Cancel

**cCaption**<br>
Character expression to display as the dialog caption.<br>

### Example

	* Demonstrate GETFILE()
	CLEAR ALL
	CLOSE ALL
	SET CONSOLE ON
	ACTIVATE CONSOLE
	CLEAR
	
	? GETFILE("dbf,idx","Select",2,"Please select a file")


### Return Value
Character<br><br>

 
### Note
GETFILE() returns the string Untitled is the New or None buttons are Clicked and returns an empty character string if the Cancel button is clicked.<br><br>

### See Also
[[FULLPATH()]] Function<br>
[[GETDIR()]] Function<br>
[[GETPICT()]] Function<br>
[[LOCFILE()]] Function<br>
[[PUTFILE()]] Function<br>
