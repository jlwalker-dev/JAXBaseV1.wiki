RESTORE FROM cFile [ALL LIKE cSkeleton | EXCEPT cSkeleton] [ADDITIVE]<br>

**Warning:** This command is deprecated and may be removed in a future version.<br><br>

### Status
Slated for after Version 1.0<br><br>

### Remarks
Retrieves variables and arrays saved in a variable file and places them in memory.<br><br>

### Parameters
**cFile**<br>
Name of variable file name to restore to memory.<br>

**ALL LIKE Skeleton**<br>
Specifies that all variables and arrays that match Skeleton will be saved.<br>

**ALL EXCEPT Skeleton**<br>
Specifies that all variables and arrays except those that match Skeleton will be saved.<br>

**ADDITIVE**<br>
If present, the variables in the file are added to what is already in memory.<br><br>

 
### Note
If ADDITIVE is omitted, all variables in memory are removed before the variable file is restored.<br>

If a variable being restored has the same name and scope as one that exists, it overwrites the value.<br>

If a private variable in the file is restored and there is no identical named private variable in memory, it becomes a private variable in the current scope. <br>

Public variables are restored as public variables.

Local variables are restored as local variables in the current scope.<br><br>


### See Also
[[DIMENSION]] Command<br>
[[LOCAL]] Command<br>
[[PUBLIC]] Command<br>
[[PRIVATE]] Command<br>
[[SAVE TO]] Command<br>
[[JAXBase Concepts: Scope Clauses]]<br>
