PRIMARY()<br>


### Remarks
Returns the name of the primary index of a SQL or JAXBase table.<br><br>


### Example
	* Demonstrate primary()
	CLEAR ALL
	CLOSE ALL
	SET EXCLUSIVE ON
	SET CONSOLE ON
	ACTIVATE CONSOLE
	CLEAR
	
	* open a table and get the primary key index name
	? primary()

### Return Value
Character<br><br>

### Note
A JAXBase Primary index is the first registered index if it is set as UNIQUE and NOT NULL.  If it does not meet those requirements then it is simply considered the first registered index of the table.<br>

You cannot move an JAXBase index into the first registered position if there is already a UNIQUE / NOT NULL index as the first index.


### See Also
[[INDEX]] Command<br>
[[REMOVE INDEX]] Command<br>
[[SET ORDER]] Command<br>
[[SET PRIMARY TO]] Command<br>
[[USE]] Command<br>
