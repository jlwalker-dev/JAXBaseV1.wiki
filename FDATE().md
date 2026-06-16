FDATE(cFileName)<br>


### Remarks
Returns the last modified DateTime of the specified file.<br><br>

### Parameters
**cFileName**<br>
A character expression indicating the name of a file.<br>

### Example

	* Demonstrate FDATE()
	CLEAR ALL
	CLOSE ALL
	SET CONSOLE ON
	ACTIVATE CONSOLE
	CLEAR
	
	? FDATE(_JAXFolder+"data\counties.dbf")


### Return Value
Numeric<br><br>

### Note
FDATE() returns the last modified date of a file.  If a Fully Qualified File Name (FQFN) is not given, then JAXBase will search for the file in the default path list.  If the file is not found, then an error is generated.<br><br>

### See Also
[[DATETIME()]] Fucntion<br>
[[FTIME()]] Function<br>
[[LUPDATE()]] Fuction<br>
[[FULLPATH()]] Function<br>
[[SET PATH]] Command<br>

[[A through E]]<br>
[[F through L]]<br>
[[M through Y]]
