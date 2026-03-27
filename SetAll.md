SETALL(cClassName|cBaseClassName, cProperty, eValue)<br><br>

The _SetAll_ method provides a way to set a specific property of all children objects of a class or base class to a specific value and is very handy when repainting a control via the _Refresh_ method.<br>

Here is an example of using the _SetAll_ method to disable all controls that are a TEXTBOX class or base class.<br>

	ThisForm.SetAll("textbox","enable",.F.)
