CURSORTOJSON(cFileName [, nWorkArea | cAlias [, lInclude]])

### Remarks
Creates a file filled with a JSON definition of the indicated cursor or table.<br>

<br>

### Parameters
**cFileName**<br>
Path and Filename to create<br>

**nWorkArea | cAlias**<br>
Numeric expression indicating the work area or character expression indicating the table alias to query.<br>

**lInclude**<br>
If true (.T.) then the JSON file will include the data from the records not marked for deletion.<br>

<br>

### Example

	USE (_JAXFolder+"data\polldata")
	SELECT TOP 20 * to myCursor
	? CURSORTOJSON("c:\temp\testjson.txt")

<br>

### Return Value
Numeric<br>

<br>

### Note
CURSORTOJSON() returns the number of records written to the file.<br>

<br>

### See Also
[[CURSORTOXML()]] Function<br>
[[JSONTOCURSOR()]] Function<br>
[[XMLTOCURSOR()]] Function<br>
