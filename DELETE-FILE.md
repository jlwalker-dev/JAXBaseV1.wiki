DELETE FILE cFileName<br>

### Status
Slated for Version 1.0<br><br>

### Remarks
Deletes the indicated file from storage.<br><br>

### Abbreviation
DEL FILE<br><br>

### Parameters
**cFileName**<br>
Character literal file name to delete.<br><br>

### Example
>`* Demonstrate DELETE FILE`<br>
>`CLEAR ALL`<br>
>`CLOSE ALL`<br>
>`SET CONSOLE ON`<br>
>`ACTIVATE CONSOLE`<br>
>`CLEAR`<br>
>
>`STRTOFILE("HELLO!","test.txt",0)	&& Overwrite if it exists`<br>
>`DELETE FILE text.txt`<br>
>
>`IF FILE("test.txt")`<br>
>`	? "DELETE FAILED"`<br>
>`ENDIF`<br><br>


### Note
If the file does not exist, the command is ignored, otherwise if there is a problem with deleting the file, an error is generated.<br>

You may use wildcards in the name to delete more than one file at a time.<br><br>

### See Also
[[ADIR()]] Function<br>
[[DIR / DIRECTORY]] Command<br>
[[CREATE FILE]] Command<br>
[[MODIFY FILE]] Command<br>
