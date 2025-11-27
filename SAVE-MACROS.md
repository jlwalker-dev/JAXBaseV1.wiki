SAVE MACROS TO cFile [ALL LIKE cSkeleton | EXCEPT cSkeleton]<br>


### Status
Slated for after Version 1.0<br><br>

### Remarks
Saves all ON KEY LABEL macros to the specified file.<br><br>

### Parameters
### cFile<br>
Character literal name file that the macros will be saved.<br>

**ALL LIKE Skeleton**<br>
Specifies that all variables and arrays that match Skeleton will be saved.<br>

**ALL EXCEPT Skeleton**<br>
Specifies that all variables and arrays except those that match Skeleton will be saved.<br>

### Example
>`* Demonstrate SAVE MACROS`<br>
>`CLEAR ALL`<br>
>`CLOSE ALL`<br>
>`SET CONSOLE ON`<br>
>`ACTIVATE CONSOLE`<br>
>`CLEAR`<br>
>
>`ON KEY LABEL F5 ? "HELLO"`<br>
>`SAVE MACROS TO lcMacro`<br>
>`ON KEY LABEL F5`<br>
>`RESTORE MACROS FROM lcMacro`<br>
>`KEYBOARD "{F5}"`<br>


### Note
If the file extension is not supplied, .fky is used.<br>

If a path is not supplied, the default path is used.<br>

### See Also
[[CLEAR]] Commands<br>
[[KEYBOARD]] Command<br>
[[ON KEY LABEL]] Command<br>
[[PLAY]] Command<br>
[[RESTORE MACROS]] Command<br>
