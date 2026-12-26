SCATTER TO ArrayName | MEMVAR | NAME ObjectName | JSON varName<br>
&nbsp;&nbsp;&nbsp;&nbsp;[FIELDS FieldNameList | FIELDS LIKE Skeleton | FIELDS EXCEPT Skeleton]<br>
&nbsp;&nbsp;&nbsp;&nbsp;[ADDITIVE] | [MEMO] | [BLANK]<br>


### Remarks
Moves information from the current record to memory.<br>

<br>

### Abbreviation
SCAT<br>

<br>

### Parameters
**TO cArrayName**<br>
Copies specified fields to an array.  If the ADDITIVE keyword exists, an error is generated.<br>

**MEMVAR**<br>
Memory variables are created to hold the fields in the current record.  If the memory variables already exist, they are overwritten.<br>

**NAME cObject**<br>
The current fields are moved to an object variable based on the EMPTY class.<br>

**JSON varName**<br>
Places field information into a JSON variable.<br>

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
Adds the fields to the memory/json object.  If the object exists, the matching properties are overwritten.  If it does not exist, it is created.  You cannot use ADDITIVE with arrays.<br>

<br>

### Example

	* Demonstrate SCATTER
	CLEAR ALL
	CLOSE ALL
	SET CONSOLE ON
	ACTIVATE CONSOLE
	CLEAR
	
	USE (_JAXFolder+"data\polldata")
	SCATTER NAME oInfo
	SCATTER JSON cInfo
	
	DISPLAY MEMORY LIKE ?Info

<br>

### Note
You must have an variable name after TO, NAME, or JSON to specify where to save the requested fields.  MEMVAR saves the fields to memory using the same names.<br>

When scattering to an array, if the ARRAY does not exist, it is created with the corresponding columns.  If the array name does exist, it is overwritten.<br>

You can only SCATTER one row at a time.<br><br>

<br>

### See Also
[[REPLACE]] Command<br>
[[GATHER]] Command<br>
[[EMPTY]] Class<br>