LOADPICTURE(cFileName,oPictureObject)<br>


### Remarks
Loads a picture file into a PICTURE class object.<br><br>

### Parameters
**cFileName**<br>
Absolute file name to load.<br>

**oPictureObject**<br>
Picture class object to load to which the file information is loaded.<br><br>

### Example

	* Demonstrate LOADPICTURE() in a GUI environment
	* A text only environment will generate an error
	CLEAR ALL
	CLOSE ALL
	SET CONSOLE ON
	ACTIVATE CONSOLE
	CLEAR
	
	oPic=CREATEOBJECT("Picture")
	oPic.Left=0
	oPic.Right=0
	LOADPICTURE(_JAXFolder+"graphics\JAX.jpg", oPic)
	
	oFrm=CREATEOBJECT("Form")
	oFrm.ADDOBJECT(oPic)
	oFrm.Show()
	INKEY(15)


### Return Value
Logical<br><br>

 
### Note
LOADPICTURE() provides a cross-platform way to deal with pictures.  The picture class object must already exist, and the picture and picture properties will be loaded to the object without modifying any of the other properties (such as position).<br><br>

LOADPICTURE() returns a value of true (.T.) if the picture loads to the object, otherwise it returns a value of false.  The ERRORNO property of LOADPICTURE() gives a JAXBase error result of an error occurs.  The ERROR method can be used to create a custom error routine.<br><br>

### See Also
[[GETPICTURE()]] Function<br>
[[SAVEPICTURE()]] Function<br>
[[Picture]] Class<br>
