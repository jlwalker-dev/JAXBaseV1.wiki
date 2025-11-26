DIRECTORY [cSkeleton] [TO PRINTER [PROMPT] | TO FILE cFileName [ADDITIVE]]<br>


### Remarks
List the directory contents to the active console, printer, or to a text file.<br><br>

### Abbreviation
DIR<br><br>

### Parameters
**cSkeleton**<br>
Character literal of filename with or without wild card characters.<br>

**TO PRINTER [PROMPT]** (Slated for Version 1.0)<br>
Send the directory information out to the active printer or to a printer you choose if PROMPT is included.<br>

**TO FILE cFileName [ADDITIVE]**<br>
Sends the directory information out to the cFileName defined with a character literal.  If ADDITIVE is included, the directory is append to the file, otherwise it is overwritten.<br><br>

### Example
>`* Demonstrate DIRECTORY`<br>
>`CLEAR ALL`<br>
>`CLOSE ALL`<br>
>`SET CONSOLE ON`<br>
>`ACTIVATE CONSOLE`<br>
>`CLEAR`<br>
>
>`DIR (_JAXHome+"\*.*")`<br><br>


### Note
You can add path information to the cSkeleton and cFileName.  If cSkeleton contains spaces, you must make it into an expression, such as ("c:\my text folder\*.txt")<br>

The wildcards ? and * can be used in cSkeleton.  If no files match cSkeleton, then a message indicating no files will be sent to the output device.<br>

If an error occurs while trying to list the directory information, such as media, network, or printer error then an error will be generated.<br><br>

### See Also
[[SET DEFAULT]] Command<br>
[[ADIR()]] Function<br>
