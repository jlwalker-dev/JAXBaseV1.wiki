NDX(nIndex [,nWorkArea | cAlias])


Status
Slated for Version 0.8

Remarks
Returns the name of the specified index in the current or specified work area or alias.

Parameters
nIndex
Numeric expression indicating what index name to return from the index list.

nWorkArea
Numeric expression that indicates which work area to use.

cAlias
Character expression that indicates which alias to use.

Example
* Demonstrate NDX()
CLEAR ALL
CLOSE ALL
SET EXCLUSIVE ON
SET CONSOLE ON
ACTIVATE CONSOLE
CLEAR

USE (_JAXFolder+"data\counties")
SET INDEX TO Counties_ByState
? NDX(1)

Return Value
Character

 
Note
If nIndex does not match an index entry, an empty character value is returned.

If nIndex references a structural index (Slated for Version 2.0) then the name will be returned in the format CDXNameStem + pipe character (|) + IndexName.  If it is an IDX file, just the file name stem of the IDX file is returned.

See Also
INDEX Command
KEY() Function
SET INDEX Command
USE Command
