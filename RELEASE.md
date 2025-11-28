RELEASE [cVarList] [ALL]


Status
Slated for Version 1.0
Remarks
Releases the specified variables from memory, freeing up resources.

Parameters
cVarList
Comma delimited character literals specifying the names of variables to release from memory.

ALL
Releases all variables from memory

Example
* Demonstrate
CLEAR ALL
CLOSE ALL
SET CONSOLE ON
ACTIVATE CONSOLE
CLEAR

A=5
B=3
C=7
LIST MEMORY

?
RELEASE C,D
LIST MEMORY


Note
If a variable name in the list does not exist, it is ignored.

See Also
LOCAL Command
PRIVATE Command
PUBLIC Command
