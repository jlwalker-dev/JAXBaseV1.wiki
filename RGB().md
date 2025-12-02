RGB(nRec, nGreen, nBlue)<br>


### Remarks
Returns an integer value based on red/green/blue values.<br><br>

### Parameters
**nRed**<br>
Numeric expression from 0 to 255 indicating intensity of the Red color.<br>

**nGreen**<br>
Numeric expression from 0 to 255 indicating intensity of the Green color.<br>

**nBlue**<br>
Numeric expression from 0 to 255 indicating intensity of the Blue color.<br><br>

### Example

	* Demonstrate RBG()
	CLEAR ALL
	CLOSE ALL
	SET CONSOLE ON
	ACTIVATE CONSOLE
	CLEAR
	
	oForm=CREATEOBJECT("FORM")
	oForm.Show
	=INKY(5)
	oForm.BackColor=RGB(0,0,255) && set background to blue
	=INKY(5)
	oForm.BackColor=RGB(0,255,0) && set background to green
	=INKY(5)
	oForm.BackColor=RGB(255,255,255) && set background to white
	=INKY(5)
	RELEASE oForm


### Return Value
Numeric<br>

 
### Note
The value created by RGB() can be used to set color properties in objects.<br><br>

### See Also
[[GETCOLOR()]] Function<br>
[[BackColor Property]]<br>
[[ForeColor property]<br>
