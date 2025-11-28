SAVE TO cFile [ALL LIKE Skeleton | ALL EXCEPT Skeleton]<br>

**Warning:** This command is deprecated and may be removed in a future version.<br><br>


### Status
Slated for after Version 1.0<br><br>

### Remarks
Stores current variables and arrays to a variable file (.mem).<br><br>

### Parameters
**cFile**<br>
Character literal indicating name of file to save.<br>

**ALL LIKE Skeleton**<br>
Specifies that all variables and arrays that match Skeleton will be saved.<br>

**ALL EXCEPT Skeleton**<br>
Specifies that all variables and arrays except those that match Skeleton will be saved.<br><br>

### Example
>`* Demonstrate SAVE TO`<br>
>`CLEAR ALL`<br>
>`CLOSE ALL`<br>
>`SET CONSOLE ON`<br>
>`ACTIVATE CONSOLE`<br>
>`CLEAR`<br>
>
>`A=10`<br>
>`SAVE TO TEST1`<br>
>`A=1`<br>
>`LIST MEMORY`<br>
>`RESTORE FROM TEST1`<br>
>`LIST MEMORY`<br><br>


### Note
Use the RESTORE FROM command to place saved variables back into memory.<br>

You cannot save objects to a variable file.<br><br>

### See Also
[[LOCAL]] Command<br>
[[PRIVATE]] Command<br>
[[PUBLIC]] Command<br>
[[RESTORE FROM]] Command<br>
