RESTORE MACROS FROM cFile [ALL LIKE cSkeleton | EXCEPT cSkeleton] [ADDITIVE]<br>


### Status
Slated for after Version 1.0<br><br>

### Remarks
Restores all macros from a macro file.<br><br>

### Parameters
**cFile**<br>
Name of macro file used to restore saved macros.<br>

**ALL LIKE Skeleton**<br>
Specifies that all variables and arrays that match Skeleton will be saved.<br>

**ALL EXCEPT Skeleton**<br>
Specifies that all variables and arrays except those that match Skeleton will be saved.<br><br>

### Example
>`* Demonstrate RESTORE MACROS`<br>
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
If the file extension is not supplied, .fky is assumed.<br>

If the file does not contain valid macro definitions, an error is generated.<br>

Only the macro definitions found in the file will be altered.<br><br>

### See Also
[[CLEAR]] Commands<br>
[[KEYBOARD]] Command<br>
[[ON KEY LABEL]] Command<br>
[[PLAY]] Command<br>
[[RESTORE MACROS]] Command<br>
