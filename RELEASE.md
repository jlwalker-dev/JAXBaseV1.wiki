RELEASE [cVarList] [ALL]<br>


### Status
Slated for Version 1.0<br><br>

### Remarks
Releases the specified variables from memory, freeing up resources.<br><br>

### Parameters
**cVarList**<br>
Comma-delimited character literals specifying the names of variables to release from memory.<br>

**ALL**<br>
Releases all variables from memory<br>

### Example
>`* Demonstrate RELEASE`<br>
>`CLEAR ALL`<br>
>`CLOSE ALL`<br>
>`SET CONSOLE ON`<br>
>`ACTIVATE CONSOLE`<br>
>`>`CLEAR`<br>
>
>`A=5`<br>
>`B=3`<br>
>`C=7`<br>
>`LIST MEMORY`<br>
>
>`?`<br>
>`RELEASE C,D`<br>
>`LIST MEMORY`<br>


### Note
If a variable name in the list does not exist, it is ignored.<br>

### See Also
[[LOCAL]] Command<br>
[[PRIVATE]] Command<br>
[[PUBLIC]] Command<br>
