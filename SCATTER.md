SCATTER TO ARRAY ArrayName | MEMVAR | NAME ObjectName | JSON varName<br>
&nbsp;&nbsp;&nbsp;&nbsp;[FIELDS FieldNameList | FIELDS LIKE Skeleton | FIELDS EXCEPT Skeleton]<br>
&nbsp;&nbsp;&nbsp;&nbsp;[ADDITIVE] | [MEMO] | [BLANK]<br>


### Status
Slated for Version 0.8<br><br>

### Remarks
Moves information from the current record to memory.<br>

### Abbreviation
SCAT<br>

### Parameters
**TO ARRAY cArrayName**<br>
Copies specified fields to an array.  If the ADDITIVE keyword exists, an error is generated.<br>

**MEMVAR**<br>
Memory variables are created to hold the fields in the current record.  If the memory variables already exist, they are overwritten.<br>

**NAME cObject**<br>
The current fields are moved to an object based on the EMPTY class.<br>

**JSON cExpression**<br>
Places field information into a JSON string.<br>

**FIELDS FieldList**<br>
Specifies the fields to populate from the array.<br>

**FIELDS LIKE**<br>
Specifies a field skeleton where matching fields are populated from the array.<br>

**FIELDS EXCEPT**<br>
Specifies fields to skip when populating from an array<br>

**MEMO**<br>
Memo, general, and blob fields are usually ignored with SCATTER unless the MEMO keyword is included. Arrays cannot be used with the MEMO keyword.<br>

**BLANK**<br>
Creates or updates the memory objects with empty values instead of field values.<br>

**ADDITIVE**<br>
Adds the fields to the memory objects.  If the memory variable or object exists, it is overwritten.  If it does not exist, it is created.  You cannot use ADDITIVE with arrays.<br><br>

### Example
>`* Demonstrate SCATTER`<br>
>`CLEAR ALL`<br>
>`CLOSE ALL`<br>
>`SET CONSOLE ON`<br>
>`ACTIVATE CONSOLE`<br>
>`CLEAR`<br>
>
>`USE (_JAXFolder+"data\polldata")`<br>
>`SCATTER NAME oInfo`<br>
>`SCATTER JSON cInfo`<br>
>
>`DISPLAY MEMORY LIKE ?Info`<br>


### Note
You must have ARRAY, MEMVAR, NAME, or JSON after TO to specify where to save the requested fields.<br>

When scattering to an array, if the ARRAY does not exist, it is created with the corresponding columns.  If the array name does exist, it is overwritten.<br>

You can only SCATTER one row at a time.<br><br>

### See Also
[[REPLACE]] Command<br>
[[GATHER]] Command<br>
