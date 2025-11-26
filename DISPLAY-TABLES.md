DISPLAY TABLES [DATABASE [cDbSkeleton]] [SESSION nID] [TO PRINTER [PROMPT] | TO FILE FileName [ADDITIVE]] [NOCONSOLE]<br>


### Status
Slated for Version 1.0<br><br>

### Remarks
Displays all open tables in a data session or tables in a database.<br><br>

### Parameters
### DATABASE [cDbSkeleton]<br>
If included, displays the tables any open database matching cDBSkeleton.  If cDbName is not included, lists the tables in the current database.<br>

### SESSION nID<br>
If included, displays the tables for the  data session, otherwise just the tables in the current data session.<br>

**TO PRINTER [PROMPT]**<br>
Sends the directory information out to the active printer or to a printer you choose if PROMPT is included.<br>

**TO FILE cFileName [ADDITIVE]**<br>
Sends the directory information out to the cFileName defined with a character literal.  If ADDITIVE is included, the directory is append to the file, otherwise it is overwritten.<br><br>

### Example
>`* Demonstrate DISPLAY TABLES`<br>
>`CLEAR ALL`<br>
>`CLOSE ALL`<br>
>`SET CONSOLE ON`<br>
>`ACTIVATE CONSOLE`<br>
>`CLEAR`<br>
>
>`USE (_JAXFolder+"data\polldata")`<br>
>`SELECT 1`<br>
>`USE (_JAXFolder+"data\phonebook")`<br>
>
>`DISPLAY TABLES`<br><br>


 
### Note
If displaying to console, then the display pauses after a screen full and you must press a key or click a mouse button to continue.  Pressing the ESC or CTRL+C key cancels the operation.<br>

If displaying to a printer or file and NOCONSOLE is not included, the information will also go to the active console (if one exists), but the display will not pause.<br>

If a database is not open and DATABASE is included without a cDbSkeleton, an error message will be generated.  If cDbSkeleton does not contain a wildcard (* or ?) and there is no match, an error message will be generated.<br><br>

### See Also
[[ASESSIONS()]] Funtion<br>
[[DISPLAY Commands]]<br>
[[LIST Commands]]<br>
[[OPEN DATABASE]] Command<br>
[[USE]] Command<br>
