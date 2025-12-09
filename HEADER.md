### Remarks
The header class exposes the internal header information of a table or cursor.  


### Properties

Property | Data Type | Description
-- | -- |  --
Alias | Character |  Alias name
Buffered | Logical |  Is the tabled buffered (Ver 2)
CodePage | Numeric |  Code page of the table (Ver 2)
Connection | Character  | SQL Connection associated with this table
DBCLink | Character | Is this a VFP Database Container?
Exlusive | Logical | Opened exclusively if .T.
Fields | Array | Array in the format as specified in [[AFIELDS()]] function
FQFN | Character | Fully Qualified File Name of the table including drive and path designations
HasMemo | Logical | Has a memo field if .T.
HeaderByte | Numeric | Header byte
HeaderLen | Numeric | Header length
IDX | Array | Array describing the index with the following columns<br>1 - Name (character)<br>2 - Is Registered (logical)<br>3 - Key Clause (character)<br>4 - For Clause (character)<br>5 - DESCENDING or ASCENDING (character)<br>6 - Index type (character)<br>&nbsp;&nbsp;&nbsp;**R** - Regular<br>&nbsp;&nbsp;&nbsp;**C** - Candidate<br>&nbsp;&nbsp;&nbsp;**U** - Unique
IsDBC | Logical | .T. if a database container
LastUpdate | Character | Displayed in YY/MM/DD format
NoUpdate | Logical | Table or cursor cannot be updated if .T.
RecordLen | Numeric | Length of each record
TableName | Character | Name of the table or cursor
TableType | Character | **T** - Table<br>**C** - Cursor<br>**V** - View (Ver 2)
TableRef | Character |  If populated, indicates the main SQL table used to create this result. Tables referenced in joins are not included.   Only a cursor has this field populated when appropriate.

<br>

### Notes
The header class is the Empty class populated with header properties.<br>

A header class that is created using CreateObject() will take on the properties of the header for the current table or cursor.  If no table or cursor is open, you will be given an empty header class.<br>

Changing the properties of a header object that was copied from the header of a current table or cursor will not alter the table or cursor.<br><br>

### See Also
[[AFIELDS()]] Function<br>
[[CREATE CURSOR/TABLE]] Command<br>
[[USE]] Command<br>