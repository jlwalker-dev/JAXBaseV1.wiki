CREATE FORM [cFormName] [AS cClassName FROM cClssLibrary]<br>


### Status
Slated for Version 1.0<br>

### Abbreviation
CREA FORM<br>

### Remarks
Opens the Form Editor and creates a new SCX file named after cFormName.<br>

### Parameters
**cFormName**<br>
Character literal of the form name to create.<br>

**AS cClassName FROM cClassLibrary**<br>
Character literal of the class to copy from cClassLibrary.<br>

### Note
If the base class of cClassName is not a form, an error is generated.<br>

JAXBase creates an SCX table very similar to the VFP SCX table.  JAXBase can use a SCX from VFP, but once altered by JAXBase, that SCX will be incompatible with VFP.<br>

Like VCX, MNX, RPX, and LBX files, JAXBase uses the SCX table to create an intermediate source file and will not use the SCX table during runtime.<br>


### See Also
[[COMPILE]] Command<br>
[[DO FORM]] Command<br>
[[MODIFY FORM]] Command<br>
[[Form Designer]]<br>
