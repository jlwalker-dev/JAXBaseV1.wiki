JSONTOCURSOR(cJSONFile [, cAlias [, lAppendData]])<br>

### Remarks
Creates a cursor using a JSON file.<br><br>

### Parameters
**cJSONFile**<br>
Character expression holding the name of the JSON file to convert.<br>

**cAlias**<br>
Character expression holding a legal cursor name.  If not provided then an alias name will be provided.  If the alias already exists, an error will be raised.<br>

**lAppendData**<br>
If true (.T.), any data provided in the JSON file will be appended to the cursor.<br>

<br>

### Return Value
Numeric<br><br>

### Note
CURSORTOJSON() returns the number of records written.  If an error occurs during the process, the cursor will not be created, or the cursor being appended to may contain invalid or partial data.<br><br>

### See Also
[[CURSORTOJSON()]] Function<br>
[[CURSORTOXML()]] Function<br>
[[XMLTOCURSOR()]] Function<br>
