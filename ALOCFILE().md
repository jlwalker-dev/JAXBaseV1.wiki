ALOCFILE(ArrayName, cFileName, lRecurse)<br>


### Remarks
Attempts to locate the file and return the absolute path with the file name(s) in an array. <br><br>

### Parameters
**ArrayName**<br>
Name of array to create containing any files that match cFileName.<br>

**cFileName**<br>
Character expression with a file name.<br>

**lRecurse**<br>
Logical expression indicating that ALOCFILE() should recurse sub-folders.<br>

### Example
>`* Demonstrate ALOCFILE()`<br>
>`CLEAR ALL`<br>
>`CLOSE ALL`<br>
>`SET EXCLUSIVE ON`<br>
>`SET CONSOLE ON`<br>
>`ACTIVATE CONSOLE`<br>
>`CLEAR`<br>
>
>`ALOCFILE(aFiles,"*.*")`<br>
>`DISPLAY MEMORY LIKE aFiles`<br>


### Return Value
Numeric<br>

### Note
ALOCFILE() returns the number of elements created corresponding to the number of files found.<br>

If cFileName does not have an absolute path, then ALOCFILE() will attempt to search based on what was given and use the JAXBase path list to continue the search.<br>

Care must be taken if setting lRecurse is true (.T.) as this could cause ALOCFILE() to search a large number of folders and files, slowing down processing.<br>

If ArrayName does not exist, it will be created.  If it exists, it will be overwritten, and the number of elements will correspond to the number of files found.  If no results were found, the ArrayName is not created or modified.<br>

 
### See Also
[[ADIR()]] Function<br>
[[FILE()]] Function<br>
[[GETFILE()]] Function<br>
[[GETPICTURE()]] Function<br>
[[PUTFILE()]] Function<br>
[[SET PATH]] Command<br>
