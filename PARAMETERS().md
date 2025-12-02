PARAMETERS()


Status
Slated for Version 0.6

Remarks
Returns the number of parameters most recently passed to a program, procedure, method, or user defined function.

Example
* Demonstrate 
CLEAR ALL
CLOSE ALL
SET CONSOLE ON
ACTIVATE CONSOLE
CLEAR

DO TEST1 WITH 1,5,.T.,"HI"
RETURN

PROCEDURE TEST1
APARAMETERS aParms
? PARAMETERS()
RETURN


Return Value
Numeric

Note
PARAMETERS() is useful to know how many parameters were passed, allowing error checking and decisions on default values.

See Also
APARAMETERS Command
DO Command
FUNCTION Command
LPARAMETERS Command
PARAMETERS Command
PROCEDURE Command
