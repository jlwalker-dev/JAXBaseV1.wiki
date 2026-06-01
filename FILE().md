FILE(cFileName [,nFlags])<br>


### Remarks
Returns a value of true (.T.) if the specified file exists.<br><br>

### Parameters
**cFileName**<br>
Character expression of the file name to search.  <br>

**nFlags**<br>
Numeric expression where 0 (default) indicates that Hidden and System files should be ignored, while 1 indicates that all files are checked.<br><br>

Example

	* Demonstrate FILE()
	CLEAR ALL
	CLOSE ALL
	SET CONSOLE ON
	ACTIVATE CONSOLE
	CLEAR
	
	? FILE(_JAXFolder+"data\counties.dbf")


### Return Value
Logical<br>

### Note
If the cFileName is not a Fully Qualified File Name (FQFN), then JAXBase will search for the file in the path list.<br>

Returns a value of true (.T.) if the file is found.<br><br>

### See Also
[[ADIR()]] Function<br>
[[CD]] Command<br>
[[FULLPATH()]] Function<br>
[[GETFILE()]] Function<br>
[[LOCFILE()]] Function<br>

Functions [[F through L]]<br>
