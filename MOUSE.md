MOUSE [TO xPos, yPos] [MOVE xPixels, yPixels] {CLICK LEFT | MIDDLE | RIGHT]<br>


### Remarks
The mouse command is used to move the mouse cursor around in order to create automation.<br>

### Parameters
**TO xPos, yPos**<br>
Moves the mouse cursor to the absolute x,y position.<br>

**MOVE xPixels, yPixels**<br>
Moves the mouse cursor the number of pixels along the x and y axis.<br>

**CLICK LEFT | MIDDLE | RIGHT**<br>
Simulates the clicking of the Left, Middle, or Right mouse key.<br><br>

### Example
>`* Demonstrate MOUSE command`<br>
>`CLEAR ALL`<br>
>`CLOSE ALL`<br>
>`SET CONSOLE ON`<br>
>`ACTIVATE CONSOLE`<br>
>`CLEAR`<br>
>
>`aFRM=CREATEOBJECT("FORM")`<br>
>`aFRM.WindowType=1	&& Modal`<br>
>`aFRM.LEFT=100`<br>
>`aFRM.TOP=100`<br>
>`aFRM.SHOW`<br>
>
>`* Move onto the form then to the top right corner`<br>
>`MOUSE TO aFRM.LEFT+20, aFRM.TOP+30 TO aFRM.LEFT+aFRM.WIDTH, aFROMTOP`<br>
>`INKEY(3)`<br>
>
>`* Move down and left into the close icon and click to close the form`<br>
>`MOUSE MOVE -5,-5 CLICK LEFT`<br>


### Note
Creating automation in a JAX application is a straightforward task using the KEYBOARD and MOUSE commands.<br>

You can use the TO, MOVE, and CLICK parameters in the same statement.<br><br>

### See Also
KEYBOARD Command<br>
