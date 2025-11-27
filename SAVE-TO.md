SAVE TO cFile [ALL LIKE Skeleton | ALL EXCEPT Skeleton]


Status
Slated for after Version 1.0

Remarks
Stores current variables and arrays to a variable file (.mem).

Parameters
cFile
Character literal indicating name of file to save.

ALL LIKE Skeleton
Specifies that all variables and arrays that match Skeleton will be saved.

ALL EXCEPT Skeleton
Specifies that all variables and arrays except those that match Skeleton will be saved.

Example
* Demonstrate SAVE TO
CLEAR ALL
CLOSE ALL
SET CONSOLE ON
ACTIVATE CONSOLE
CLEAR

A=10
SAVE TO TEST1
A=1
LIST MEMORY
RESTORE FROM TEST1
LIST MEMORY


Note
Use the RESTORE FROM command to place saved variables back into memory.

You cannot save objects to a variable file.

See Also
LOCAL Command
PRIVATE Command
PUBLIC Command
RESTORE FROM Command
