DISPLAY FILES [cSleleton] [TO PRINTER [PROMPT] | TO FILE FileName [ADDITIVE]]<br>


### Status
Slated for Version 1<br><br>

### Remarks
Display the directory contents to the active console, printer, or to a text file.<br><br>

### Parameters
**cSkeleton**<br>
Character literal of filename with or without wild card characters.<br>

**TO PRINTER [PROMPT]**<br>
Sends the directory information out to the active printer or to a chosen printer if PROMPT is included.<br>

**TO FILE cFileName [ADDITIVE]**<br>
Sends the directory information out to the cFileName defined with a character literal.  If ADDITIVE is included, the directory is appended to the file, otherwise it is overwritten.<br><br>

### Example
>`* Demonstrate DISPLAY FILES`<br>
>`CLEAR ALL`<br>
>`CLOSE ALL`<br>
>`SET CONSOLE ON`<br>
>`ACTIVATE CONSOLE`<br>
CLEAR`<br>
>
>`DISPLAY FILES (_JAXHome+"\*.*")`<br>


### Note
If the output device is a console, then the directory is paused after every screen-full and you must press a key or click a mouse button to continue.  If the ESC key is pressed, output stops.<br>

You can add path information to the cSkeleton and cFileName.<br>

The ? and * wildcards can be used in cSkeleton, but not cFileName.  If no files match cSkeleton, then a message indicating no files will be sent to the output device.<br>

If an error occurs while trying to list the directory information, a JAXBase error generated.<br><br>

### See Also
[[ADIR()]] Function<br>
[[DISPLAY Commands]]<br>
[[LIST Commands]]<br>