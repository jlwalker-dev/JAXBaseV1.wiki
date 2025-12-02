JSONTOCURSOR(cJSONFile, cCursor)<br>

### Remarks
Writes JSON data to a cursor.<br><br>

### Parameters
**cJASON**<br>
Character expression holding the name of the JSON file to convert.<br>

**cCursor**
Character expression holding the name of the cursor to create or append to.<br><br>

### Return Value
Numeric<br><br>

### Note
CURSORTOJSON() returns the number of records written.  If an error occurs during the process, the cursor will not be created, or the cursor being appended to may contain invalid or partial data.<br><br>

### See Also
[[CURSORTOJSON()]] Function<br>
[[CURSORTOXML()]] Function<br>
[[XMLTOCURSOR()]] Function<br>
