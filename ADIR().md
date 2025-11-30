ADIR(ArrayName [,cFileSkeleton, [,cAttribute, [,nFlag]]])<br>


### Remarks
Puts information about files in the default path, or the specified location, and returns the number of rows returned to the array.<br>

### Parameters
**ArrayName**<br>
Name of array to create.  <br>

**cFileSkeleton**<br>
A character expression of a valid path and file name.  The file name can consist of wildcards.<br>

**cAttribute**<br>
String expression containing any combination of the letters D, H, and S where D returns subdirectory names, H returns hidden file names, and S returns System file names.  By default, directory names, hidden and system files are not returned.<br>

**nFlag**<br>
Numeric expression indicating case of filenames returned.<br><br>


nFlag | Description
-- | --
0 | (default) Returns the filename in original case
1 | Returns the filename in uppercase
2 | Returns the filename in lowercase
10 | Returns the full path and filename in original case
11 | Returns the full path and filename in upper case
12 | Returns the full path and filename in lower case

### Example
>`* Demonstrate the ADIR() function`<br>
>`CLEAR ALL`<br>
>`CLOSE ALL`<br>
>`CLEAR`<br>
>
>`ADIR(aMyDir,_JAXFolder+"data\*.dbf")`<br>
>
>`* Displays file name, size, date last modified, time last modified, attributes`<br>
>`DISPLAY MEMO LIKE aMyDir`<br>


### Returns
Numeric<br>
