PARAMETERS()<br>


### Remarks
Returns the number of parameters most recently passed to a program, procedure, method, or user defined function.<br><br>

### Example

	* Demonstrate PARAMETERS()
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


### Return Value
Numeric<br><br>

### Note
PARAMETERS() is useful to know how many parameters were passed, allowing error checking and decisions on default values.<br><br>

### See Also
[[APARAMETERS]] Command<br>
[[DO]] Command<br>
[[FUNCTION]] Command<br>
[[LPARAMETERS]] Command<br>
[[PARAMETERS]] Command<br>
[[PROCEDURE]] Command<br>
