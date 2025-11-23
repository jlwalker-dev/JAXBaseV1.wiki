APPEND FROM JSON cExpression [FOR lExpression] [FIELDS FieldList | FIELDS LIKE Skeleton | FIELDS EXCEPT]<br><br>

### Remarks
Appends one or more JSON records to a table.<br>

### Parameters
**cExpression**<br>
Character expression containing a valid JASON string.<br>

**FOR lExpression**<br>
Conditional expression that controls whether a record is appended from the array.<br>

**FIELDS FieldList**<br>
Specifies the fields to populate from the array.<br>

**FIELDS LIKE**<br>
Specifies a field skeleton where matching fields are populated from the array.<br>

**FIELDS EXCEPT**<br>
Specifies fields to skip when populating from an array<br><br>

### Example
>`* Demonstrate APPEND FROM JASON`<br>
>`CLEAR ALL`<br>
>`CLOSE ALL`<br>
>`SET EXCLUSIVE ON`<br>
>`SET CONSOLE ON`<br>
>`ACTIVATE CONSOLE`<br>
>`CLEAR`<br>
>
>`cJSON="[{Name:"John Smith", Age:20, ShoeSize:10},{Name:"Jane Doe", Age: 18, ShoeSize:6.5}]"`<br>
>`CREATE TABLE TEST1 (Name C(20), Age I)`<br>
>`APPEND FROM JSON cJSON	&& Adds two records to TEST1`<br><br>


 
### Note
Each JSON record appends a record to the table.<br>

When appending a record, any field names in the JSON string that match field names in the table are used.  Extra JSON fields are ignored.  Fields with no matching JSON fields are left empty.<br>

The APPEND FROM JSON command will work with JAXBase tables and cursors.  To update a SQL table, first append to a table or cursor and use the UPDATE Command.<br><br><br>


### See Also
[[GETJSON()]] Function<br>
[[JSONTOOBJ()]] Function<br>
[[OBJTOJSON()]] Function<br>
[[PUTJSON()]] Function<br>
[[UPDATE]] command<br>
