FILETOSTR(cFileName)<br>


### Remarks
Returns the contents of the specified file.<br><br>

### Parameters
**cFileName**<br>
Character expression of the file name to search.  <br><br>



### Example

	* Demonstrate FILETOSTR
	CLEAR ALL
	CLOSE ALL
	SET CONSOLE ON
	ACTIVATE CONSOLE
	CLEAR
	
	? FILETOSTR(_JAXFolder+"data\states.dbf")


### Return Value
Character<br>

### Note
If the cFileName is not a Fully Qualified File Name (FQFN), then JAXBase will search for the file in the path list.<br>

The contents of the file will be returned as a string.<br>

If the file does not exist, an error will be generated.<br><br>

### See Also
[[STRTOFILE()]] Function<br>
[[JAXBase System Capacities]]<br>

Functions [[F through L]]<br>
