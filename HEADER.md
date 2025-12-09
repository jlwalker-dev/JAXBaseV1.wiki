### Remarks
The header class exposes the internal header information of a table or cursor.  


### Properties

Property | Data Type | Attributes | Default Value | Description
-- | -- | -- | -- | --
Alias | Character | | | Alias name
Buffered | Logical | | | 
Class | Character | P | CUSTOM | Name of the class   control is based upon
ClassID | Character | P |   | JAXBase object ID   assigned at initialization
ClassLibrary | Character | P |   | Indicates if the   class is part of a class library
CodePage | Numeric | | |
Connection | Character | | | 
DBCLink | Character | | | 
Enabled | Logical |   | .T. | Indicates if the   form can respond to user events
Exlusive | Logical | | | 
Fields | Array | | | Array in the format as specified in [[AFIELDS]] function
FQFN | Character | | | Fully Qualified File Name of the table including drive and path designations
HasMemo | Logical | | | 
HeaderByte | Numeric | | |
HeaderLen | Numeric | | |
IDX | Array | | | Array describing the index with the following columns<br>1 - Name (character)<br>2 - Is Registered (logical)<br>3 - Key Clause (character)<br>4 - For Clause (character)<br>5 - DESCENDING or ASCENDING (character)<br>6 - Index type (character)<br>&nbsp;&nbsp;&nbsp;**R** - Regular<br>&nbsp;&nbsp;&nbsp;**C** - Candidate<br>&nbsp;&nbsp;&nbsp;**U** - Unique
IsDBC | Logical | | | 
LastUpdate | Character | | Displayed in YY/MM/DD format
NoUpdate | Logical | | | 
Objects | Object[] | P |   | Array of child   objects attached to form
RecordLen | Numeric | | |
TableName | Character | | | 
TableType | Character | | | 
TableRef | Character | | | 
<br>

### Notes
A header class that is created using CreateObject() will take on the properties of the header for the current table or cursor.  If no table or cursor is open, you will be given an empty header class.<br>

Changing the properties of a header object that was copied from the header of a current table or cursor will not alter the table or cursor.<br><br>

### See Also
