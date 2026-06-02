GATHER FROM ARRAY|JSON cExpr | MEMVAR | NAME cObject | <br>
&nbsp;&nbsp;&nbsp;&nbsp;[FIELDS FieldList | FIELDS LIKE Skeleton | FIELDS EXCEPT Skeleton]<br>
&nbsp;&nbsp;&nbsp;&nbsp;[MEMO][BLANK]<br>


### Status
Slated for Version 0.8<br><br><br>

### Remarks
Moves information from memory to the current record.<br><br>

### Abbreviation
GATH<br><br>

### Parameters
**cExpr**<br>
cExpr is a variable name literal or an expression in parentheses holding the name of the array or JSON variable.  You cannot use a JSON string in place of the variable name.<br>

<br>

**FROM ARRAY**<br>
If a FIELDS expression exists, works from Column 1 to column x filling in the fields of the record.  <br>

If there are no FIELDS expression, starts with the first field and moves towards the last field, filling them in with information from the columns of the array, except for MEMO, GENERAL, and BLOB fields are always skipped.<br>

<br>

**FROM JSON**<br>
Works similar to the NAME option where the properties of the JSON object are used to fill in fields.  If there is no match to a field name, it is not updated.  Extra properties are ignored.<br>

<br>

**MEMVAR**<br>
Memory variables that match the fields in the table are used to update the current record.<br>

**NAME cObject**<br>
The object's properties are used to find matching field names to update.<br>

**JSON cExpression**<br>
Places matching field information from the JSON object in the record.<br>

**FIELDS FieldList**<br>
Specifies the fields to populate from the array.<br>

**FIELDS LIKE**<br>
Specifies a field skeleton where matching fields are populated from the array.<br>

**FIELDS EXCEPT**<br>
Specifies fields to skip when populating from an array.<br>

**MEMO**<br>
Updates memo, general, and blob fields if there are matching memory references.  MEMO will not work with FROM ARRAY.<br>
 
**BLANK**<br>
If there is a FIELDS expression, blanks out all values for the matching fields.  Otherwise, blanks out the fields with matching names in memory.<br><br>

### Example
>`* Demonstrate GATHER`<br>
>`CLEAR ALL`<br>
>`CLOSE ALL`<br>
>`SET CONSOLE ON`<br>
>`ACTIVATE CONSOLE`<br>
>`CLEAR`<br>
>
>`cInfo="{Name:"JOHN SMITH", Age: 30},{Name:JANE DOE",Age: 28}"`<br>
>
>`CREATE TABLE TEST1 (Name C(20), Age I) `<br>
>`GATHER FROM JSON cInfo`<br>
>`BROWSE`<br>


### Note
You must have ARRAY, MEMVAR, NAME, or JSON after FROM to specify how to save the requested fields.
When gathering from an array, If there are too few columns, the rest of the fields are ignored, and if there are too many columns, the rest of the columns are ignored.<br>

If there is more than one row in the array, the extra rows are ignored.<br>

If a JSON string has more than one entry, only the first entry is used to is update the current record.<br><br>

### See Also
[[REPLACE]] Command<br>
[[SCATTER]] Command<br>

