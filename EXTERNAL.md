EXTERNAL ARRAY cArrayList<br>
EXTERNAL FILE | PROGRAM | CLASS | CLASSLIB | FORM | LABEL | QUERY cName<br>


### Status
Slated for Version 2.0<br><br>

### Remarks
During compilation, JAXBase looks for references to arrays and files in the code.  The EXTRNAL command overrides missing references to various files or arrays in the program where they are referenced.<br><br>

### Parameters
**ARRAY cArrayList**<br>
List of comma-delimited character literals indicating arrays that are initialized externally to the current program, procedure, method, or event.<br><br>

**FILE | PROGRAM | CLASS | CLASSLIB | FORM | LABEL | QUERY cName**<br>
Indicates the type of eternal file and name.<br><br>

### Example
>`* Demonstrate EXTERNAL`<br>
>`SET CONSOLE ON`<br>
>`ACTIVATE CONSOLE`<br>
>`CLEAR`<br>
>
>`EXTERNAL FORM (_JAXFolder+"samples\testform.scx")`<br>
>`DO FORM TEST`<br>


### Note
If a listed parameter name matches a the name of an unknown array, it is assumed that the parameter will be an array.<br><br>


### See Also
[[BUILD APPLICATION]] Command<br>
[[BUILD EXECUTABLE]] Command<br>
[[BUILD PROJECT]] Command<br>
