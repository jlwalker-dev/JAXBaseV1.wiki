ADIR(ArrayName [,cFileSkeleton, [,cAttribute, [,nFlag]]])


Remarks
Puts information about files in the default path, or the specified location, and returns the number of rows returned in the array.

Parameters
ArrayName
Name of array to create.  

cFileSkeleton
A character expression of a valid path and file name.  The file name can consist of wildcards.

cAttribute
String expression containing any combination of the letters D, H, and S where D returns subdirectory names, H returns hidden file names, and S returns System file names.  By default, directory names, hidden and system files are not returned.

nFlag
Numeric expression indicating case of filenames returned.


nFlag | Description
-- | --
0 | (default) Returns the filename in original case
1 | Returns the filename in uppercase
2 | Returns the filename in lowercase
10 | Returns the full path and filename in original case
11 | Returns the full path and filename in upper case
12 | Returns the full path and filename in lower case

Example
* Demonstrate the ADIR() function
CLEAR ALL
CLOSE ALL
CLEAR

ADIR(aMyDir,_JAXFolder+"data\*.dbf")

* Displays file name, size, date last modified, time last modified, attributes
DISPLAY MEMO LIKE aMyDir	


Returns
Numeric
