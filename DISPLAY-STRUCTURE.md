DISPLAY STRUCTURE [IN nWorkArea | cAlias] [TO PRINTER [PROMPT] | TO FILE FileName [ADDITIVE]] [NOCONSOLE]<br>


### Status
Slated for Version 1.0<br><br>

### Remarks
Displays the structure of an open JAXBase DBF or cursor.<br><br>

### Parameters
**IN nWorkArea | cAllias**<br>
Numeric work area literal or character literal for alias name of table to use.<br>

**TO PRINTER [PROMPT]**<br>
Sends the directory information out to the active printer or to a printer you choose if PROMPT is included.<br>

**TO FILE cFileName [ADDITIVE]**<br>
Sends the directory information out to the cFileName defined with a character literal.  If ADDITIVE is included, the directory is append to the file, otherwise it is overwritten.<br><br>


### Example
>`* Demonstrate DISPLAY STRUCTURE`<br>
>`CLEAR ALL`<br>
>`CLOSE ALL`<br>
>`SET CONSOLE ON`<br>
>`ACTIVATE CONSOLE`<br>
>`CLEAR`<br>
>
>`USE (_JAXFolder+"data\polldata")`<br>
>`DISPLAY STRUCTURE`<br>


### Note
If displaying to console, then the display pauses after a screen full and you must press a key or click a mouse button to continue.  Pressing the ESC or CTRL+C key cancels the operation.<br>

If displaying to a printer or file and NOCONSOLE is not included, the information will also go to the active console (if one exists), but the display will not pause.<br><br>

### See Also
[[AFIELDS() Function<br>
[[DISPLAY Commands]]<br>
[[LIST Commands]]<br>
