FSIZE(cFieldName [, nWorkArea | cAlias])
FSIZE(cFilename)


Remarks
Returns the size in bytes of the specified file.

Parameters
cFieldName
Character expression containing a field name.

nWorkArea
Numeric expression indicating the work area to check.

cTableAlias
Character expression indicating the alias of the table to check.

cFileName
Character expression containing a file name.

Example
* Demonstrate FSIZE()
CLEAR ALL
CLOSE ALL
SET EXCLUSIVE ON
SET CONSOLE ON
ACTIVATE CONSOLE
CLEAR

? "File size ",FSIZE(_JAXFolder+"data\counties.dbf")
USE (_JAXFolder+"data\counties")
? "Field size",FSIZE("name")


Return Value
Numeric

Note
If the cFileName is not a Fully Qualified File Name (FQFN), then JAXBase will search for the file in the path list.  If found, it will return the size in bytes.  If not, it will return 0.

For field size, if there is no table open in the work area you specify, FSIZE() returns 0.  If you specify an alias and it does not exist, an error is generated.

 
When a field size is returned, it should be noted that the following fields always return the following values.

Field   Type | Size   Returned
-- | --
Currency | 8
Date | 8
DateTime | 8
Double | 8
Integer | 4
Logical | 1
Memo | 4
Blob | 4
General | 4

Currency, DateTime, Double, and Integer fields are binary encoded character fields.

Dates are stored as text data in yyyymmdd format.

Memo, Blob, and General fields are integer values that are pointers to the location of the data in the FPT file.

Logical fields hold the characters T or F which is translated to .T. and .F. values.


Field sizes can also be obtained using the DISPLAY STRUCTURE command or AFIELDS() function.

See Also
AFIELDS() Function
DISPLAY STRUCTURE Command
FCOUNT() Function
Table File Structure
JAXBase Data Types
DBF Files

