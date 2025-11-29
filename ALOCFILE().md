ALOCFILE(ArrayName, cFileName, lRecurse)


Remarks
Attempts to locate the file and return the absolute path with the file name(s) in an array. 

Parameters
ArrayName
Name of array to create containing any files that match cFileName.

cFileName
Character expression with a file name.

lRecurse
Logical expression indicating that ALOCFILE() should recurse sub-folders.

Example
* Demonstrate 
CLEAR ALL
CLOSE ALL
SET EXCLUSIVE ON
SET CONSOLE ON
ACTIVATE CONSOLE
CLEAR

ALOCFILE(aFiles,"*.*")
DISPLAY MEMORY LIKE aFiles


Return Value
Numeric

Note
ALOCFILE() returns the number of elements created corresponding to the number of files found.

If cFileName does not have an absolute path, then ALOCFILE() will attempt to search based on what was given and use the JAXBase path list to continue the search.

Care must be taken if setting lRecurse is true (.T.) as this could cause ALOCFILE() to search a large number of folders and files, slowing down processing.

If ArrayName does not exist, it will be created.  If it exists, it will be overwritten, and the number of elements will correspond to the number of files found.  If no results were found, the ArrayName is not created or modified.

 
See Also
ADIR() Function
FILE() Function
GETFILE() Function
GETPICTURE() Function
PUTFILE() Function
SET PATH Command
