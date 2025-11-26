DO cProgram1 | cProcedure [IN cProgram2] [WITH ParameterList]<br>


### Remarks
Executes a JAXBase program or procedure.<br><br>

### Parameters
**cProgram1**<br>
Specifies the name of the program to execute. <br>

**cProcedure**<br>
Specifies the name of the procedure to execute. <br>

**IN cProgram2**<br>
Executes a procedure in the program file specified with ProgramName2. When the file is located, the procedure is executed. If the program file cannot be located or the procedure cannot be located in the program file, an error is generated. <br>

**WITH ParameterList**<br>
Specifies parameters to pass to the program or procedure. <br><br>

### Note
If you do not include an extension with cProgram1, JAXBase looks for and executes versions of the program in the following order: EXE, APP, JXP, PRG.<br>

If a program was called by another program, then when execution is complete, control is returned to the calling program.  If called from the IDE command window, control is passed to the command window, otherwise control is passed back to the operating system.<br>

JAXBase looks for the cProcedure in the currently executing program. If the procedure is not located there, JAXBase then looks for the procedure in the procedure files opened with SET PROCEDURE. You can include the IN ProgramName2 clause to tell JAXBase to look for the procedure in a file you specify.<br>

The parameters listed can be expressions, memory variables, literals, fields, or user-defined functions. By default, arrays and objects are sent by reference. You can pass an array or object by value by placing it in parentheses.  An array element for a parameter is passed by value unless the element contains an object, which is passed by reference.<br>


 
### See Also
[[APARAMETERS]] Command<br>
[[CANCEL]] Comamnd<br>
[[COMPILE]] Command<br>
[[LPARAMETERS]] Command<br>
[[PARAMETERS]] Command<br>
[[QUIT]] Command<br>
[[RETURN]] Command<br>
