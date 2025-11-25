CLEAR CLASSLIB [cClassLibraryName]<br>


### Status
Slated for Version 1<br>

### Remarks
Clears all references of the specified class library from memory and closes the class library file if it is open.<br>

### Parameters
**cClassLibararyName**<br>
Literal file name of class library to open.  <br>

### Example
>`* Demonstrate CLEAR CLASSLIB`<br>
>`CLEAR ALL`<br>
>`CLOSE ALL`<br>
>`SET CONSOLE ON`<br>
>`ACTIVATE CONSOLE`<br>
>`CLEAR`<br>

### Note
A VCX extension is assumed for the cClassLibrary literal.<br>

If a name is not provided, an open dialog will prompt you for a class library to open.<br>

CLIB_EDITOR.APP in the TOOLS folder is used to modify class libraries.<br>

All user defined classes are either manually created in code or stored in class libraries.<br>

### See Also
[[SET CLASSLIB]] Command<br>
