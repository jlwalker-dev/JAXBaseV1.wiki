WITH oVar<br>
&nbsp;&nbsp;&nbsp;&nbsp;Command block<br>
ENDWITH<br>


### Status
Slated for Version 1<br><br>

### Remarks
Specifies what object to use with properties in a block of code.<br><br>

### Example
>`* Demonstrate WITH/ENDWITH`<br>
>`CLEAR ALL`<br>
>`CLOSE ALL`<br>
>`SET CONSOLE ON`<br>
>`ACTIVATE CONSOLE`<br>
>`CLEAR`<br>
>
>`WITH _MOUSE`<br>
>`	? .XPos`<br>
>`	? .YPos`<br>
>`ENDIWTH`<br>


### Note
WITH allows you a short-cut to working with an object by assuming that any .cName is a property that belongs to that object.  If the .cName literal expression is not a property of the object in the WITH command, an error is generated.<br><br>


<br>See Also
[[ADD CLASS]] Command<br>
[[CREATE CLASS]] Command<br>
[[CREATEOBJECT()]] Command<br>
