FILETOSTR(cFileName)


Remarks
Returns the contents of the specified file.

Parameters
cFileName
Character expression of the file name to search.  



Example
* Demonstrate FILETOSTR
CLEAR ALL
CLOSE ALL
SET EXCLUSIVE ON
SET CONSOLE ON
ACTIVATE CONSOLE
CLEAR

? FILETOSTR(_JAXFolder+"data\states.dbf")


Return Value
Character

Note
If the cFileName is not a Fully Qualified File Name (FQFN), then JAXBase will search for the file in the path list.

The contents of the file will be returned as a string.

If the file does not exist, an error will be generated.

See Also
STRTOFILE() Function
JAXBase System Capacities
