LOADPICTURE(cFileName,oPictureObject)


Status
Slated for Version 0.6

Remarks
Loads a picture file into a PICTURE class object.

Parameters
cFileName
Absolute file name to load.

oPictureObject
Picture class object to load to which the file information is loaded.

Example
* Demonstrate LOADPICTURE() in a GUI environment
* A text only environment will generate an error
CLEAR ALL
CLOSE ALL
SET EXCLUSIVE ON
SET CONSOLE ON
ACTIVATE CONSOLE
CLEAR

oPic=CREATEOBJECT("Picture")
oPic.Left=100
oPic.Right=100
LOADPICTURE(_JAXFolder+"graphics\JAX.jpg", oPic)
oPic.Show()
INKEY(15)


Return Value
Logical

 
Note
LOADPICTURE() provides a cross-platform way to deal with pictures.  The picture class object must already exist, and the picture and picture properties will be loaded to the object without modifying any of the other properties (such as position).

LOADPICTURE() returns a value of true (.T.) if the picture loads to the object, otherwise it returns a value of false.  The ERRORNO property of LOADPICTURE() gives a JAXBase error result of an error occurs.  The ERROR method can be used to create a custom error routine.

See Also
GETPICTURE() Function
SAVEPICTURE() Function
JAXBase Picture Class
