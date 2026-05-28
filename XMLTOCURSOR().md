XMLTOCURSOR(cExpression[, cCursor [,nFlags]])<br>


### Remarks
Converts an XML expression to a cursor and returns number of records created.<br><br>

### Parameters
**cExpression**<br>
Expression holding XML text.<br>

**cCursor**<br>
Name of cursor to create.<br>

**nFlags**<br>
Specifies how to manage the XML text.<br>

nFlag   (Additive) | Description
-- | --
1 | Preserves white space in the data
2 | Appends data to cCursor
4 | Map character fields to Varchar if set, otherwise   character fields
8 | Ignore text data over 254 characters
16 | Ignore binary fields over 254 characters

<br>

### Return Value
Numeric<br><br>

### Note
If an error occurs, the created cursor may be lost and the appended cursor may be partially updated.<br><br>

### See Also
[[CURSORTOXML()]] Function<br>
[[CURSORTOJSON()]] Function<br>
[[JSONTOCURSOR()]] Function<br>
