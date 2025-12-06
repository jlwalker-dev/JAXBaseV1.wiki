AWORKAREAS(ArrayName [, datasession])<br>

### Remarks
Returns an array listing work areas in use in the indicated data session.<br><br>

### Parameters
**ArrayName**<br>
Name of array holding the information.

**datasession**<br>
Optional numeric expression for data session to look at.  If the data session is not open, an error is raised.<br><br>

### Note
If the array name is not found, it is created.  If the name is in use, it is overwritten.  AWORKAREAS returns the number of rows in the array.

AWORKAREAS returns an array of information on the open work areas, listed in the order they were opened.

Column | Description
-- | --
1 | Work area number (numeric)
2 | Type (C=Cursor, T=DBF table, V=View)
3 | Alias
4 | Table name
5 | Table FQFN if DBF table<br>Database!Table if a SQL result, otherwise blank
6 | Record count (numeric)
