RELEASE [cVarList]<br>


### Remarks
Releases the specified variables from memory, freeing up resources.<br><br>

<br>

### Parameters
**cVarList**<br>
Comma-delimited character literals specifying the names of variables to release from memory.<br>

<br>

### Example
	
	* Demonstrate RELEASE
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

<br>

### Note
If a variable name in the list does not exist, it is ignored.<br>

<br>

### See Also
[[LOCAL]] Command<br>
[[PRIVATE]] Command<br>
[[PUBLIC]] Command<br>
[[CLEAR]] Command<br>
