GETOBJECT(cExpr)

### Remarks
Returns the object referenced by the expression.<br><br>

### Parameters
**cExpr**<br>
Character expression that contains a valid object name.<br><br>

### Example

	Form1=CREATEOBJECT("form")
	Form1.Name="TestForm"
	
	Txt = CREATEOBJECT("textbox")
	Txt.Name="TestText"
	
	obj=GETOBJECT("testform.testtext")
	? obj.name

<br>

### Notes
The value in cExpression needs to be a fully qualified object name, but will respect any active WITH statements.<br>