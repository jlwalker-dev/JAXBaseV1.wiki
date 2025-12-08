CURSORTOJSON(cFileName [, nWorkArea | cAlias])

### Remarks
Creates a file filled with a JSON definition of the indicated cursor or table.

### Parameters
**cFileName**<br>
Path and Filename to create<br>

**nWorkArea | cAlias**<br>
Numeric expression indicating the work area or character expression indicating the table alias to query.<br><br>

### Example

	USE (_JAXFolder+"data\polldata")
	SELECT TOP 20 * to myCursor
	? CURSORTOJSON("c:\temp\testjson.txt")


### Return Value
Numeric<br><br>

### Note
CURSORTOJSON() returns the number of records written to the file.

### See Also
[[CURSORTOXML()]] Function<br>
[[JSONTOCURSOR()]] Function<br>
[[XMLTOCURSOR()]] Function<br>
