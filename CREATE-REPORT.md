CREATE REPORT cReport [AS cClassName FROM cClssLibrary | cDEFFile]<br>


### Status
Slated for after Version 1.0<br>

### Abbreviation
CREA REPO<br>

### Remarks
Open the report editor and create a new RPX file.<br>

### Parameters
**cReport**<br>
Character literal name of the label RPX file to create.<br>

**cClassName**<br>
Character literal of the class to copy from cClassLibrary or DEF file.<br>

**cClassLibrary**<br>
Character literal name of the VCX class library to get the cClassName definition.<br>

**cDEFFile**<br>
Name of DEF file that holds cClassName<br>


### Note
If the cReport file already exists, it is overwritten.<br>

### See Also
[[MODIFY REPORT]] Command<br>
[[REPORT Class]]<br>
[[Report Designer]]<br>
