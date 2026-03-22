REGISTER [IMAGE] cFileName [AS cImageName]<br><br>

### Remarks
Registers the image into the JAXBase image library using the provided name.<br><br>

### Parameters
**cFileName**<br>
The path and name of the file to load.<br>

**AS cImageName**<br>
The name the image is registered under.<br><br>

### Example

	RegisterImage("CommandButton.png","CBtn")
	oCmd=createobject("commandbutton",[name='cbtn';picture='cbtn'])

<br>

### Notes
If the AS clause is not included or no value is given for cImageName, the stem of cFileName will be used.<br>

Registered image names must be unique, otherwise an error will be raised.<br><br>

### See Also
[[CommandButton]] class<br>
[[CommandGroup]] class<br>
[[Container]] class<br>
[[Form]] class<br>
[[Image]] class<br>
[[ToolBar]] class<br>
[[ToolButton]] class<br>
