DO cProgram1 | cProcedure [IN cProgram2] [WITH ParameterList]


Remarks
Executes a JAXBase program or procedure.

Parameters
cProgram1
Specifies the name of the program to execute. 

cProcedure
Specifies the name of the procedure to execute. 

IN cProgram2
Executes a procedure in the program file specified with ProgramName2. When the file is located, the procedure is executed. If the program file cannot be located or the procedure cannot be located in the program file, an error is generated. 

WITH ParameterList
Specifies parameters to pass to the program or procedure. 

Note
If you do not include an extension with cProgram1, JAXBase looks for and executes versions of the program in the following order: EXE, APP, JXP, PRG.

If a program was called by another program, then when execution is complete, control is returned to the calling program.  If called from the IDE command window, control is passed to the command window, otherwise control is passed back to the operating system.

JAXBase looks for the cProcedure in the currently executing program. If the procedure is not located there, JAXBase then looks for the procedure in the procedure files opened with SET PROCEDURE. You can include the IN ProgramName2 clause to tell JAXBase to look for the procedure in a file you specify.

The parameters listed can be expressions, memory variables, literals, fields, or user-defined functions. By default, arrays and objects are sent by reference. You can pass an array or object by value by placing it in parentheses.  An array element for a parameter is passed by value unless the element contains an object, which is passed by reference.


 
See Also
CANCEL Comand
COMPILE Command
APARAMETERS Command
LPARAMETERS Command
PARAMETERS Command
QUIT Command
RETURN Command
