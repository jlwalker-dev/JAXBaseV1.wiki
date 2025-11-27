SAVE MACROS TO cFile [ALL LIKE cSkeleton | EXCEPT cSkeleton]


Status
Slated for after Version 1.0

Remarks
Saves all ON KEY LABEL macros to the specified file.

Parameters
cFile
Character literal name file that the macros will be saved.

ALL LIKE Skeleton
Specifies that all variables and arrays that match Skeleton will be saved.

ALL EXCEPT Skeleton
Specifies that all variables and arrays except those that match Skeleton will be saved.

Example
* Demonstrate SAVE MACROS
CLEAR ALL
CLOSE ALL
SET CONSOLE ON
ACTIVATE CONSOLE
CLEAR

ON KEY LABEL F5 ? "HELLO"
SAVE MACROS TO lcMacro
ON KEY LABEL F5
RESTORE MACROS FROM lcMacro
KEYBOARD "{F5}"


Note
If the file extension is not supplied, .fky is used.

If a path is not supplied, the default path is used.

See Also
CLEAR Commands
KEYBOARD Command
ON KEY LABEL Command
PLAY Command
RESTORE MACROS Command
