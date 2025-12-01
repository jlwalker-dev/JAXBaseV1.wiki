JSONTOCURSOR(cJSONFile, cCursor)

Status
Slated for Version 2.0

Remarks
Writes JSON data to a cursor.

Parameters
cJASON
Character expression holding the name of the JSON file to convert.

cCursor
Character expression holding the name of the cursor to create or append to.

Return Value
Numeric

Note
CURSORTOJSON() returns the number of records written.  If an error occurs during the process, the cursor will not be created, or the cursor being appended to may contain invalid or partial data.

See Also
CURSORTOJSON() Function
CURSORTOXML() Function
XMLTOCURSOR() Function
