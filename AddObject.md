The AddObject method is used to add an object to a control.<br>

Add object works in two ways:

	oForm=CREATEOBJECT("form")
	oForm.AddObject("TextBox")  && Add by describing the control
	
	oText=CREATEOBJECT("textbox")
	oForm=AddObject(oText)      && Add the actual object
	

The classes that support the AddObject method include:<br>
[[CommandGroup]], [[Container]], [[Form]], [[Menu]], [[MenuItem]], [[OptionGroup]], [[PageFrame]], [[Page]], [[ToolBar]]<br>

### See Also
[[Class Refernece]]
