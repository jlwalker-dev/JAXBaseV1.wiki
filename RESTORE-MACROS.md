RESTORE MACROS FROM cFile [ALL LIKE cSkeleton | EXCEPT cSkeleton] [ADDITIVE]


Status
Slated for after Version 1.0

Remarks
Restores all macros from a macro file.

Parameters
cFile
Name of macro file used to restore saved macros.

ALL LIKE Skeleton
Specifies that all variables and arrays that match Skeleton will be saved.

ALL EXCEPT Skeleton
Specifies that all variables and arrays except those that match Skeleton will be saved.

Example
* Demonstrate RESTORE MACROS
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
If the file extension is not supplied, .fky is assumed.

If the file does not contain valid macro definitions, an error is generated.

Only the macro definitions found in the file will be altered.

See Also
CLEAR Commands
KEYBOARD Command
ON KEY LABEL Command
PLAY Command
RESTORE MACROS Command
