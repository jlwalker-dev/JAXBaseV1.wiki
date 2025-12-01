FILE(cFileName [,nFlags])



Remarks
Returns a value of true (.T.) if the specified file exists.

Parameters
cFileName
Character expression of the file name to search.  

nFlags
Numeric expression where 0 (default) indicates that Hidden and System files should be ignored, while 1 indicates that all files are checked.

Example
* Demonstrate FILE()
CLEAR ALL
CLOSE ALL
SET EXCLUSIVE ON
SET CONSOLE ON
ACTIVATE CONSOLE
CLEAR

? FILE(_JAXFolder+"data\counties.dbf")


Return Value
Logical

Note
If the cFileName is not a Fully Qualified File Name (FQFN), then JAXBase will search for the file in the path list.

Returns a value of true (.T.) if the file is found.

See Also
ADIR() Function
CD Command
FULLPATH() Function
GETFILE() Function
LOCFILE() Function
