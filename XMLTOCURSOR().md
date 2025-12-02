XMLTOCURSOR(cExpression[, cCursor [,nFlags]])


Status
Slated for Version 2.0

Remarks
Converts an XML expression to a cursor and returns number of records created.

Parameters
cExpression
Expression holding XML text.

cCursor
Name of cursor to create.

nFlags
Specifies how to manage the XML text.

nFlag   (Additive) | Description
-- | --
1 | Preserves white space in the data
2 | Appends data to cCursor
4 | Map character fields to Varchar if set, otherwise   character fields
8 | Ignore text data over 254 characters
16 | Ignore binary fields over 254 characters

Return Value
Numeric

Note
If an error occurs, the created cursor may be lost and the appended cursor may be partially updated.

See Also
CURSORTOXML()
CURSORTOJSON()
JSONTOCURSOR()
