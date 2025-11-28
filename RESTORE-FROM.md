RESTORE FROM cFile [ALL LIKE cSkeleton | EXCEPT cSkeleton] [ADDITIVE]


Status
Slated for after Version 1.0

Remarks
Retrieves variables and arrays saved in a variable file and places them in memory.

Parameters
cFile
Name of variable file name to restore to memory.

ALL LIKE Skeleton
Specifies that all variables and arrays that match Skeleton will be saved.

ALL EXCEPT Skeleton
Specifies that all variables and arrays except those that match Skeleton will be saved.

ADDITIVE
If present, the variables in the file are added to what is already in memory.

Example
* Demonstrate RESTORE FROM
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
If a variable being restored has the same name and scope as one that exists, it overwrites it.

Public and private variables in the file are restored as private variables during runtime. 
Public variables are restored as public variables if restored in the IDE command window.
Local variables are always restored as local variables.

If ADDITIVE is omitted, all variables in memory are removed before the variable file is restored.

See Also
DIMENSION Command
LOCAL Command
PUBLIC Command
PRIVATE Command
SAVE TO Command
JAXBase Concepts: Scope Clauses
