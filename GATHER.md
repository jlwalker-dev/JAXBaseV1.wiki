GATHER FROM cArrray | JSON cExpr | MEMVAR | NAME cObject | <br>
&nbsp;&nbsp;&nbsp;&nbsp;[FIELDS FieldList | FIELDS LIKE Skeleton | FIELDS EXCEPT Skeleton]<br>
&nbsp;&nbsp;&nbsp;&nbsp;[MEMO][BLANK]<br>


### Remarks
Moves information from memory to the current record.<br><br>

### Abbreviation
GATH<br><br>

### Parameters
**FROM cArray**<br>
Starts with the first field and moves towards the last field, filling them in with information from the elements of the array, except for MEMO, GENERAL, and BLOB fields which are always skipped.<br>

<br>

**JSON cExpr**<br>
Works similar to the NAME option where the properties of the JSON object are used to fill in fields.  If there is no match to a field name, it is not updated.  Extra properties are ignored.<br>

<br>

**MEMVAR**<br>
Memory variables that match the fields in the table are used to update the current record.<br>

**NAME cObject**<br>
The object's properties are used to find matching field names to update.<br>

<br>

**FIELDS FieldList**<br>
Specifies the fields to populate from the array.<br>

<br>

**FIELDS LIKE**<br>
Specifies a field skeleton where matching fields are populated from the array.<br>

<br>

**FIELDS EXCEPT**<br>
Specifies fields to skip when populating from an array.<br>

<br>

**MEMO**<br>
Updates memo, general, and blob fields if there are matching memory references.  MEMO will not work with FROM cArray.<br>
 
<br>

**BLANK**<br>
If there is a FIELDS expression, blanks out all values for the matching fields.  Otherwise, blanks out the fields with matching names in memory.<br><br>

<br>

### Example

	* Demonstrate GATHER
	CLEAR ALL
	CLOSE ALL
	SET CONSOLE ON
	ACTIVATE CONSOLE
	CLEAR
	
	* Only the JOHN SMITH entry will be added to the table
	cInfo="[{Name:"JOHN SMITH", Age: 30},{Name:JANE DOE",Age: 28}]"
	
	CREATE TABLE TEST1 (Name C(20), Age I)
	GATHER FROM JSON cInfo
	BROWSE

<br>

### Note
When gathering from an array, If there are too few columns, the rest of the fields are ignored, and if there are too many columns, the rest of the columns are ignored.<br>

If there is more than one row in the array, the extra rows are ignored.<br>

If a JSON string is an array, only the first element is used to update the current record.<br>

<br>

### See Also
[[REPLACE]] Command<br>
[[SCATTER]] Command<br>

