AOBJTOCLIENT(ArrayName,oObject)


Status
Slated for Version 0.6

Remarks
Creates an array containing position information for the specified object.

Parameters
oObject
Object on which to return position information.

Example
* Demonstrate OBJTOCLIENT
CLEAR ALL
CLOSE ALL
SET EXCLUSIVE ON
SET CONSOLE ON
ACTIVATE CONSOLE
CLEAR

Frm1=CREATEOBJECT("FORM")
Frm1.Height=100
Frm1.Width=200

Frm1.ADDOBJECT("lblTest1","label")
Frm1.Caption="Hello"
Frm1.lblTest.Left=30
Frm1.lblTest.Top=40

? CLIENTTOOBJ(aClient,Frm1.lblTest1)
LIST MEMORY LIKE aClient


Return Value
Numeric

 
Note
If ArrayName does not exist, it is created, otherwise it is overwritten with the correct number of corresponding elements.

Each array element contains an object with the following properties.

Property | Data   Type | Description
-- | -- | --
BaseClass | Character | Baseclass of object
Height | Numeric | Height of object
Left | Numeric | Pixels oObject is from the left edge
Name | Character | Name of object
Object | Object | Object Reference
Top | Numeric | Pixels oObject is from top of object
Width | Numeric | Width of object

The first row will contain the oObject with zero as Left and Width.  Subsequent rows will contain the hierarchy of objects that contain oObject, and the left and width values indicate where oObject is in relation to each object in the hierarchy.

As an example: If you create a form with a container that holds a pageframe and an object that is placed on a page, the OBJTOCLIENT() array will contain 5 rows.  The first row will be for oObject, the second row will contain the page information, the third row will contain the pageframe information, the fourth row will contain the container information, and the fifth row will contain the form information.  If the form is part of a form set, there will be an additional row for the formset, but all numeric properties for a formset are always zero as it is not a visual object.


See Also
Height Property
Left Property
Name Property
Top Property
Width Property

