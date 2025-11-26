DISPLAY OBJECTS [LIKE cObjectSkeleton] [TO PRINTER [PROMPT] | TO FILE FileName [ADDITIVE]] [NOCONSOLE]<br>


### Status
Slated for Version 1.0<br><br>

### Remarks
Displays all active user defined objects in memory to a device.<br><br>

### Parameters
**LIKE cSkeleton**<br>
Specifies a variable skeleton containing wild cards is used to match the variables to display.<br>

**TO PRINTER [PROMPT]**<br>
Sends the variable information out to the active printer or to a chosen printer if PROMPT is included.<br>

**TO FILE cFileName [ADDITIVE]**<br>
Sends the variable information out to the cFileName defined with a character literal.  If ADDITIVE is included, the information is append to the file, otherwise it is overwritten.<br><br>

### Example
>`* Demonstrate DISPLAY OBJECTS`<br>
>`CLEAR ALL`<br>
>`CLOSE ALL`<br>
>`SET CONSOLE ON`<br>
>`ACTIVATE CONSOLE`<br>
>`CLEAR`<br>
>
>`DISPLAY OBJECTS LIKE *`<br>


### Note
Normally DISPLAY OBJECTS will not display JAXBase environmental objects, but If you use a cSkeleton with a wildcard that would include the JAXBase environment objects, then they will also be displayed.<br>

Each object will also have its properties at the time listed to the desired device.<br>

If the output device is a console, then the directory is paused after every screen-full and you must press a key or click a mouse button to continue.  If the ESC key is pressed, output stops.<br><br>

### See Also
[[CREATEOBJECT()]] Function<br>
[[DISPLAY Commands]]<br>
[[LIST Commands]]<br>
