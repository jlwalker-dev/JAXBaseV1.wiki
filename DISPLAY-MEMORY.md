DISPLAY MEMORY [LIKE cSkeleton] [TO PRINTER [PROMPT] | TO FILE FileName [ADDITIVE]] [NOCONSOLE] [EXTENDED]<br>


### Status
Slated for Version 1<br><br>

### Remarks
Displays all user JAXBase or user defined variables, arrays, and objects.<br><br>

### Parameters
**LIKE cSkeleton**<br>
Specifies a variable skeleton containing wild cards is used to match the variables to display.<br>

**TO PRINTER [PROMPT]**<br>
Sends the variable information out to the active printer or to a printer you choose if PROMPT is included.<br>

**TO FILE cFileName [ADDITIVE]**<br>
Sends the variable information out to the cFileName defined with a character literal.  If ADDITIVE is included, the information is append to the file, otherwise it is overwritten.<br>

**[EXTENDED]**<br>
Normally, an object will just be listed as an object.  Extended will also list the object properties at the time.<br><br>

### Example
>`* Demonstrate DISPLAY MEMORY`<br>
>`CLEAR ALL`<br>
>`CLOSE ALL`<br>
>`SET CONSOLE ON`<br>
>`ACTIVATE CONSOLE`<br>
>`CLEAR`<br>
>
>`DISPLAY MEMO LIKE _JAX* TO FILE JAXInfo.txt EXTENDED`<br>


### Note
The JAXBase environment variables will not display unless you use a cSkeleton such * or as _*.<br>

If the output device is a console, then the information display is paused after every screen-full and you must press a key or click a mouse button to continue.  If the ESC key is pressed, output stops.<br>

 
### See Also
[[CREATEOBJECT()]] Function<br>
[[DIMENSION]] Command<br>
[[DISPLAY]] Commands<br>
[[LIST]] Commands<br>
