PRIMARY([1])<br>


### Remarks
Returns the name of the primary registered index in a JAXBase table.<br><br>

### Parameters
**1**<br>
Returns the fully qualified name of the index registered to a JAXBase table.  <br><br>


### Example
	* Demonstrate primary()
	CLEAR ALL
	CLOSE ALL
	SET EXCLUSIVE ON
	SET CONSOLE ON
	ACTIVATE CONSOLE
	CLEAR
	
	* open a table and set the index
	
	? primary()
	? primary(1)

### Return Value
Character<br><br>

### Note
If the 1 parameter is omitted, the index name part of the file is returned.<br><br>


### See Also
[[INDEX]] Command<br>
[[REMOVE INDEX]] Command<br>
[[SET ORDER]] Command<br>
[[SET PRIMARY TO]] Command<br>
[[USE]] Command<br>
