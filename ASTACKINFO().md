ASTACKINFO(ArrayName)<br>


### Remarks
Creates an array that contains information on the current call stack.  Returns the number of rows created.<br>

### Parameters
**ArrayName**<br>
Name of the array that will contain the information in the following column order.<br>


Column | Description
-- | --
1 | Call stack level (starts at 1)
2 | Program name
3 | Module or Object name
4 | Module or Object source filename
5 | Line number in the source file
6 | Source line contents (if available)

### Example
>`* Demonstrate ATACKINFO()`<br>
>`CLEAR ALL`<br>
>`CLOSE ALL`<br>
>`SET CONSOLE ON`<br>
>`ACTIVATE CONSOLE`<br>
>
>`DO PROC1`<br>
>`RETURN`<br>
>
>`PROCEDURE PROC1`<br>
>`DO PROC2`<br>
>`RETURN`<br>
>
>`PROCEDURE PROC3`<br>
>`ASTACKINFO(laStack)`<br>
>`DISPLAY MEMO LIKE laStack`<br>
>`RETURN`<br>


### Return Value
Numeric<br>

 
### Note
If the array name does not exist, it will be created.  If the array name already exists, it will be overwritten and the corresponding number of rows created, or 0 if none were created.  If no rows are created, the array will not be created, and if the array name already exists, it will not be changed.<br>

ASTACKINFO() only populates column six if the source is available.<br>
	
Using the second and fourth column, you can find out if the current program is a child of a program or object.  A program will have a Fully Qualified File Name (FQFN) in column four.  If JAXBase is unable to retrieve this information, it will be blank.<br>


### See Also
[[LINENO()]] Function<br>
[[PROCEDURE]] Command<br>
[[PROGRAM()]] Function<br>

