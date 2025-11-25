CREATE LABEL cLabel [AS cClassName FROM cClssLibrary | cDEFFile]<br>


### Status
Slated for after Version 1.0<br>

### Abbreviation
CREA LABE<br>

### Remarks
Open the label editor and create a new LBX file.<br>

### Parameters
**cLabel**<br>
Character literal name of the label LBX file to create.<br>

**cClassName**<br>
Character literal of the class to copy from cClassLibrary or DEF file.<br>

**cClassLibrary**<br>
Character literal name of the VCX class library to get the cClassName definition.<br>

**cDEFFile**<br>
Name of DEF file that holds cClassName<br>

### Note
If the cLabel file already exists, it is overwritten.<br>

### See Also
[[MODIFY LABEL]] Command<br>
[[LABEL Class]]<br>
[[Label Designer]]<br>
