APPEND FROM ARRAY ArrayName [FOR lExpression] <br>
[FIELDS FieldList | FIELDS LIKE Skeleton | FIELDS EXCEPT]<br><br>

### Remarks
Append elements from an array into a table.<br><br>

### Parameters
**ArrayName**<br>
Name of array containing data for the table.<br>

**FOR lExpression**<br>
Conditional expression that controls whether a record is appended from the array.<br>

**FIELDS FieldList**<br>
Specifies the fields to populate from the array.<br>

**FIELDS LIKE**<br>
Specifies a field skeleton where matching fields are populated from the array.<br>

**FIELDS EXCEPT**<br>
Specifies fields to skip when populating from an array<br><br>

### Example
>`* Demonstrate APPEND FROM ARRAY`<br>
>`CLEAR ALL`<br>
>`CLOSE ALL`<br>
>`SET CONSOLE ON`<br>
>`ACTIVATE CONSOLE`<br>
>`CLEAR`<br>
>
>`DIMENSION aRecs[3]`<br>
>`aRecs[1]="TOM"`<br>
>`aRecs[2]="DICK"`<br>
>`aRecs[3]="MARY"`<br>
>
>`CREATE TABLE TEST1 (Name C(20), Age I)`<br>
>`APPEND FROM ARRAY aRecs`<br><br>

### Note
Memo, General, and Blob fields are ignored in APPEND FROM ARRAY<br><br>
When a table is open for shared use, APPEND FROM ARRAY locks the table header while records are being added.<br><br>
If a one-dimensional array has more elements than fields, the remainder are ignored.<br><br>
If a two-dimensional array has more columns than fields being appended in each row, the remaining elements in each row of the array are ignored.<br><br>
If there are not enough columns in an array to fill all fields, the rest are left blank.<br><br><br>

### See Also
[[APPEND]] Command<br>
[[APPEND BLANK]] Command<br>
[[BROWSE]] Command<br>
[[EDIT]] Command<br>
[[IMPORT Command]]<br>
[[INSERT]] command<br>
[[SELECT – SQL]] Command<br>
