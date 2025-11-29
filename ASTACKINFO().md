ASTACKINFO(ArrayName)


Remarks
Creates an array that contains information on the current call stack.  Returns the number of rows created.

Parameters
ArrayName
Name of the array that will contain the information in the following column order.


Column | Description
-- | --
1 | Call stack level (starts at 1)
2 | Program name
3 | Module or Object name
4 | Module or Object source filename
5 | Line number in the source file
6 | Source line contents (if available)

Example
* Demonstrate ATACKINFO()
CLEAR ALL
CLOSE ALL
SET CONSOLE ON
ACTIVATE CONSOLE

DO PROC1
RETURN

PROCEDURE PROC1
DO PROC2
RETURN

PROCEDURE PROC3
ASTACKINFO(laStack)
DISPLAY MEMO LIKE laStack
RETURN


Return Value
Numeric

 
Note
If the array name does not exist, it will be created.  If the array name already exists, it will be overwritten and the corresponding number of rows created, or 0 if none were created.  If no rows are created, the array will not be created, and if the array name already exists, it will not be changed.

ASTACKINFO() only populates column six if the source is available.
	
Using the second and fourth column, you can find out if the current program is a child of a program or object.  A program will have a Fully Qualified File Name (FQFN) in column four.  If JAXBase is unable to retrieve this information, it will be blank.


See Also
LINENO( ) Function
PROCEDURE Command
PROGRAM( ) Function

