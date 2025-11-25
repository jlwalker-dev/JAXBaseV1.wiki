CLEAR CLASS [cClassName | ALL]<br>


### Status
Slated for Version 1<br>

### Remarks
Clears all references to the named class from memory.<br>


### Parameters
**cClassName**
Literal expression of the class to clear from memory.<br>

**ALL**
Causes all class references and class libraries to be removed from memory.<br>

### Example
>`* Demonstrate CLEAR CLASS`<br>
>`CLEAR ALL`<br>
>`CLOSE ALL`<br>
>`SET CONSOLE ON`<br>
>`ACTIVATE CONSOLE`<br>
>`CLEAR`<br>
><br>
>`A=CREATEOBJECT("form")`<br>
><br>
>`DISPLAY MEMO`<br>
><br>
>`CLEAR CLASS FORM`<br>
>`DISP MEMO`<br>

### Note
Classes and class libraries opened with MODIFY CLASS are not affected by the CLEAR CLASS command.<br>

If a class name is not provided, the command is ignored.<br>
