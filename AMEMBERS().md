AMEMBERS(ArrayName, oObjectName [, nArrayContentsID] [, cFlags])<br>


### Remarks
Places the names of properties, procedures, and member objects for an object into an array.<br><br>

### Parameters
**ArrayName**<br>
Name of the array that will hold the names of the member properties, procedures, or objects.<br>

**oObjectName**<br>
Specifies the object you are interested in.  It can be an expression that evaluates to an object.<br>

**nArrayContentsID**<br>
Specifies what to place into the array based on the following table.<br>

Value | Description
-- | --
0 | Place just the property names into the array. Omitting   this parameter is the same as 0.
1 | Place the names of all properties and methods.  The array will be two-dimensional with the first column holding the name.  The second column will hold "P", "E", or "M" (Property, Event, or Method).
2 | Returns a two-dimensional array with the name of all child objects in column one, the class name in column two, and base class name in column three.

**cFlags**<br>
Modifies what is returned in the array based on the following flags.  When a flag is present, an extra column is added to the array.<br>

Flag | Description
-- | --
F | Add an extra column that lists the following attributes for each entry:<br>   P – Protected<br>   H – Hidden<br>   G – Public<br>   N – Native to the object<br>   U – User defined<br>   C – Changed since INIT<br>   I – Inherited<br>    R – Read Only

### Example
>`CLEAR ALL`<br>
>`CLOSE ALL`<br>
>`SET CONSOLE ON`<br>
>`ACTIVATE CONSOLE`<br>
>`CLEAR`<br>
>
>`lcForm=CREATEOBJECT("FORM")`<br>
>
>`AMEMBERS(lcArray, lcForm, 1)	&& Just return property names`<br>
>`DISPLAY MEMORY LIKE lcArray	&& Display the form properties`<br>


### Returns
Numeric<br><br>

### Note
If the array name does not exist, it will be created.  If the array name already exists, it will be overwritten and the corresponding number of rows created, or 0 if none were created.  If no rows are created, the array will not be created, and if the array name already exists, it will not be changed.<br><br>

### See Also
[[ADD CLASS]] Command<br>
[[AINSTANCE()]] Function<br>
[[CREATE CLASS]] Command<br>
[[CREATE CLASSLIB]] Command<br>
[[CREATEOBJECT()]] Function<br>
[[DEFINE CLASS]] Command<br>
