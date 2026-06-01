FTIME(cFileName)<br>


### Remarks
Returns the last modified date of the specified file.<br><br>

### Parameters
**cFileName**<br>
Character expression holding the file name to get the last modified date.<br><br>

### Example

	* Demonstrate FTIME()
	CLEAR ALL
	CLOSE ALL
	SET CONSOLE ON
	SET EXCLUSIVE ON
	ACTIVATE CONSOLE
	CLEAR
	
	? FTIME(_JAXFolder+"data\counties.dbf")


### Return Value
Character<br><br>

### Note
If the cFileName is not a Fully Qualified File Name (FQFN), then JAXBase will search for the file in the path list.  If found, it will return the last modified time.  If not, it will return an empty character string.<br><br>

### See Also
[[FDATE()]] Function<br>
[[SET PATH]] Command<br>
[[TOSEC()]] Function<br>
[[TOTIME()]] Function<br>

Functions [[F through L]]<br>
