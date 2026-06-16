MD5(cFieldList, lIncludeMemo])<br>


### Remark
Using the record from the table in the current work area, returns a MD5 checksum for the list of fields indicated by the comma-delimited cFieldList.<br>


### Note
Returns the checksum for the entire record if cFieldList is blank.  Wild cards are allowed, but may take extra processing time.  The pointers (but not contents) for Blob, General, and Memo fields are included if the second parameter is True (.T.), otherwise they are ignored.<br>

Use the MD5() function to generate separate checksums for Blob, General, and Memo fields.<br>

<br>

### See Also
[[A through E]]<br>
[[F through L]]<br>
[[M through Y]]
