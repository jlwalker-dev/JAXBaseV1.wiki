### Remarks
The header class exposes the internal header information of a table or cursor.  


### Properties

Property | Data Type | Attributes | Default Value | Description
-- | -- | -- | -- | --
AError | Array | P |   | Array of _ERROR   class for errors captured by the ERROR event, if active.
Alias | Character | | | Alias name
BaseClass | Character | P | CUSTOM | JAXBase class   this control inherits from
Buffered | Logical | | | 
Class | Character | P | CUSTOM | Name of the class   control is based upon
ClassID | Character | P |   | JAXBase object ID   assigned at initialization
ClassLibrary | Character | P |   | Indicates if the   class is part of a class library
CodePage | Numeric | | |
Connection | Character | | | 
DBCLink | Character | | | 
Enabled | Logical |   | .T. | Indicates if the   form can respond to user events
Exlusive | Logical | | | 
FQFN | Character | | | Fully Qualified File Name of the table including drive and path designations
HasMemo | Logical | | | 
HeaderByte | Numeric | | |
HeaderLen | Numeric | | |
IsDBC | Logical | | | 
KeyPreview | Logical |   | .F. | .T. means the   form will intercept keystrokes and send them to the KeyPress event
LastUpdate | Character | | Displayed in YY/MM/DD format
Left | Numeric |   | 0 | Leftmost position   of form in the display area
Name | Character | D | FORMx | Name of form
NoUpdate | Logical | | | 
Objects | Object[] | P |   | Array of child   objects attached to form
Parent | Object | R |   | Object to which   the form is attached
ParentClass | Character | P |   | Class of parent   object
RecordLen | Numeric | | |
TableName | Character | | | 
TableType | Character | | | 
TableRef | Character | | | 
<br>

### Notes
A header class that is created using CreateObject() will take on the properties of the header for the current table or cursor.  If no table or cursor is open, you will be given an empty header class.<br>

Changing the properties of a header object that was copied from the header of a current table or cursor will not alter the table or cursor.<br><br>

### See Also
