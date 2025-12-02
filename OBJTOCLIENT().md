AOBJTOCLIENT(ArrayName,oObject)<br>

### Remarks
Creates an array containing position information for the specified object.<br>

### Parameters
**oObject**<br>
Object on which to return position information.<br><br>

### Example

	* Demonstrate OBJTOCLIENT
	CLEAR ALL
	CLOSE ALL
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


### Return Value
Numeric<br><br>

 
### Note
If ArrayName does not exist, it is created, otherwise it is overwritten with the correct number of corresponding elements.<br>

Each array element contains an object with the following properties.<br>

Property | Data   Type | Description
-- | -- | --
BaseClass | Character | Baseclass of object
Height | Numeric | Height of object
Left | Numeric | Pixels oObject is from the left edge
Name | Character | Name of object
Object | Object | Object Reference
Top | Numeric | Pixels oObject is from top of object
Width | Numeric | Width of object

<br>
The first row will contain the oObject with zero as Left and Width.  Subsequent rows will contain the hierarchy of objects that contain oObject, and the left and width values indicate where oObject is in relation to each object in the hierarchy.<br><br>

As an example: <br>
If you create a form with a container that holds a pageframe and an textbox that is placed on a page, the OBJTOCLIENT() array for that textbox will contain 5 rows.  <br>
 * The first row will be for oObject
 * The second row will contain the page information
 * The third row will contain the pageframe information
 * The fourth row will contain the container information
 * and the fifth row will contain the form information.  

If the form is part of a form set, there will be an additional row for the formset, but all numeric properties for a formset are always zero as it is not a visual object.<br>


### See Also
[[Height Property]]<br>
[[Left Property]]<br>
[[Name Property]]<br>
[[Top Property]]<br>
[[Width Property]]<br>

