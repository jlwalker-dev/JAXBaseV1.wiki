DISPLAY DATABASE [nDatabase] [TO PRINTER [PROMPT] | TO FILE FileName [ADDITIVE]] [NOCONSOLE]<br>


### Status
Slated for Version 1.0<br><br>

### Remarks
Displays a connected SQL database to console, printer, or filename.<br><br>

### Parameters
**TO PRINTER [PROMPT]**
Sends the directory information out to the active printer or to a printer you choose if PROMPT is included.<br>

**TO FILE cFileName [ADDITIVE]**
Sends the directory information out to the cFileName defined with a character literal.  If ADDITIVE is included, the directory is appended to the file, otherwise it is overwritten.<br><br>

**NOCONSOLE**<br>
Prevents information going to a printer or file from also displaying to the active console.<br><br>

### Example
>`* Demonstrate DISPLAY DATABASE`<br>
>`CLEAR ALL`<br>
>`CLOSE ALL`<br>
>`SET CONSOLE ON`<br>
>`ACTIVATE CONSOLE`<br>
>`CLEAR`<br>
>
>`* Assumes a SQL Connection exists to a backend database`<br>
>`OPEN DATABASE TEST USING FILETOSTR("SQLConnect.dsn")`<br>
>
>`DISPLAY DATABASE TO FILE dbinfo.txt NOCONSOLE`<br><br>


### Note
If displaying to console, then the display pauses after a screen, andl and you must press a key or click a mouse button to continue.  Pressing the ESC or CTRL+C key cancels the operation.<br>

If displaying to a printer or file and NOCONSOLE is not included, the information will also go to the active console (if one exists), but the display will not pause.<br><br>

### See Also
[[DISPLAY Commands]]<br>
[[LIST]] Commands<br>
