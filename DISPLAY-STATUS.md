DISPLAY STATUS [TO PRINTER [PROMPT] | TO FILE FileName [ADDITIVE]] [NOCONSOLE]<br>


### Status
Slated for Version 1.0<br><br>

### Remarks
Displays the JAXBase status to console, printer, or file.<br><br>

### Parameters
**TO PRINTER [PROMPT]**<br>
Sends the directory information out to the active printer or to a printer you choose if PROMPT is included.<br>

**TO FILE cFileName [ADDITIVE]**<br>
Sends the directory information out to the cFileName defined with a character literal.  If ADDITIVE is included, the directory is appended to the file, otherwise it is overwritten.<br>

**NOCONSOLE**<br>
Prevents information going to a printer or file from also displaying to the active console.<br><br>

### Example
>`* Demonstrate DISPLAY STATUS`<br>
>`CLEAR ALL`<br>
>`CLOSE ALL`<br>
>`SET CONSOLE ON`<br>
>`ACTIVATE CONSOLE`<br>
>`CLEAR`<br>
>
>`DISPLAY STATUS`<br>


### Note
If displaying to console, then the display pauses after a screen full and you must press a key or click a mouse button to continue.  Pressing the ESC or CTRL+C key cancels the operation.<br>

If displaying to a printer or file and NOCONSOLE is not included, the information will also go to the active console (if one exists), but the display will not pause.<br>

DISPLAY STATUS can be very helpful when debugging a problem in your code. <br>

The DISPLAY STATUS command lists out the following information about the JAXBase Environment.<br>

**Data Environment**
* Open data sessions
* Open tables or cursor names/aliases
  * Open indexes for each table
  * Open table information
  * Open index information for each table/Cursor
* Active SQL Objects
* Active Database Connections


**Program Environment**
* Current File/Procedure being executed
* Current Line and Source line (if available)
* _JAX class properties
* _CPU class properties
*  _Drives array
* _Monitors array
* _PRINTERS information
* Current data session
* Current work area
* Current SET Command settings
* Active keyboard macros
* User defined variables, arrays, and objects

### See Also
[[DISPLAY Commands]]<br>
[[LIST Commands]]<br>
