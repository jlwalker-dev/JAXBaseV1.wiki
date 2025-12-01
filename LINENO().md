LINENO([1])


Status
Slated for Version 0.6

Remarks
Returns the line number of the currently executing program relative to the main program.

Parameters
1
Returns the line number of the currently executing program relative to the beginning of the current program or procedure.

Example
* Demonstrate 
CLEAR ALL
CLOSE ALL
SET EXCLUSIVE ON
SET CONSOLE ON
ACTIVATE CONSOLE
CLEAR

ON ERROR DO ErrHandler with LINENO()
ERROR 10
RETURN

PROCEDURE ErrHandler
PARAMETRS tnLineNo
? "Error in line",tnLineNo
return


Return Value
Numeric

Note
All source code files are limited to 4,096 lines.

See Also
ERROR() Function
MESSSAGE() Function
PROGRAM() Function
Error Messages Listed Numerically
