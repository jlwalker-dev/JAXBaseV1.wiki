INPUTBOX(cInputPrompt [,cCaption [,cDefaultValue [,nTimeout [,cTimeoutValue [,cCancelValue]]]])<br>


### Remarks
Displays the modal dialog for input of a single string.<br>

### Parameters
**cInputPrompt**<br>
Character expression to place above the input box as a prompt with 64 characters being the maximum length allowed.<br>

**cDialogCaption**<br>
Character expression to place in the caption of the dialog.<br>

**cDefaultValue**
Character expression put into the input box.<br>

**nTimeout**
Numeric expression given in milliseconds on how long to wait after the most recent keystroke before exiting the input box.<br>

**cTimeoutValue**
Character expression to return if a timeout occurs (default is empty string).<br>

**cCancelValue**
Character expression to return if the cancel button is pressed (default is empty string).<br><br>


### Example

	* Demonstrate INPUTBOX()
	CLEAR ALL
	CLOSE ALL
	SET CONSOLE ON
	ACTIVATE CONSOLE
	CLEAR
	
	? INPUTBOX("Your Text", "Enter Some Text", "Nothing Given", 15000, "Timed Out", "Canceled")


### Return Value
Character<br>

### Note
The InputBox() dialog displays an edit box and the OK and CANCEL buttons.   The OK button returns the TRIM() value of what's in the input box while the cancel button returns the cCancelValue.<br>

If the cInputPrompt is longer than 64 characters, it will be trimmed.<br>

### See Also
[[GETDATE()]] Function<br>
[[GETDIRECTORY()]] Function<br>
[[GETFILE()]] Function<br>
[[GETTIME()]] Function<br>
[[MESSAGEBOX()]] Function<br>
