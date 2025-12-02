RGB(nRec, nGreen, nBlue)


Status
Slated for Version 0.6

Remarks
Returns an integer value based on red/green/blue values.

Parameters
nRed
Numeric expression from 0 to 255 indicating intensity of the Red color.

nGreen
Numeric expression from 0 to 255 indicating intensity of the Green color.

nBlue
Numeric expression from 0 to 255 indicating intensity of the Blue color.

Example
* Demonstrate 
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


Return Value
Numeric

 
Note
The value created by RGB() can be used to set color properties in objects.

See Also
GETCOLOR() Function
BackColor Property
ForeColor property
