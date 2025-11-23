APARAMETERS ArrayName

Remarks
APARAMETERS places all parameter values passed to the routine into a local array specified as aVar. If a variable exists with that name, it becomes unavailable as the new local variable takes precedence.  If no parameters were passed, then aVar will have one element holding a .null. value.

The APARAMETERS statement must be the first executable command in a routine, otherwise an error will be generated.

By default, parameters sent using DO / WITH commands are handle where Arrays and Objects are passed by reference and all others are sent by value.  However, the APARMETERS command will generate an error if you attempt to send an array as a parameter.

Abbreviations
APAR
APARAMETER

Parameters
ArrayName
Name of the array variable to place parameters passed from the calling program.

Example
* Demonstrate APARAMETERS
Do Testing1 WITH 1,3,9,”A”
RETURN

PROCEDURE Testing1
APARAMETERS aTest
LIST MEMO LIKE aTest
RETURN

Note
If APAMETERS is used in the main program, then any parameters passed to it from outside the program, such as from a command prompt, are placed into the array by value.

See Also
ALEN()
DIMENSION
DO FORM
DO program
LPARAMETERS
PARAMETERS
User Defined Functions
