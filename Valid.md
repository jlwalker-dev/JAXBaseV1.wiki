The Valid event is fired when the focus leaves the control and the Value property was altered by the user, never when value is altered programmatically.  If the Valid event returns a false value (.F.) then focus remains with the control, otherwise focus is moved to another control.<br>

If the Valid event returns a false value (.F.) then an "Invalid Entry" popup will appear for up to 3 seconds.<br>

You can also use the Valid event to do things like start or modify a process, change a property, or bring up a dialog box.<br>

In some languages, a Valid event will cause a cascade effect rippling up through the parent list.  In JAXBase, like many XBase languages, most controls do not bubble up to the parent.<br>

If there is no code in the Column's Valid event or DODEFAULT() is executed, then he Valid event will bubble up to the Grid Valid event.  If the Grid Valid event was fired by the DODEFAULT() then the return value is passed back to the Column.<br>

	
	* Example of Column Valid Event passing its column position
	* to the Grid Valid and receiving .T. or .F. indicating
	* if focus can leave the control
	LOCAL retVal
	retVal=DODEFAULT(this.ColumnNumber)
	return retVal
	

Classes supporting the Valid event include:<br>
[[Barcode]], [[Checkbox]], [[Column]], [[ComboBox]], [[CommandGroup]], [[EditBox]], [[Grid]], [[ListBox]],  [[Spinner]], [[TextBox]]<br>


### See Also
[[Class Reference]]