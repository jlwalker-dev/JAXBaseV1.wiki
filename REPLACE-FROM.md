REPLACE FROM ArrayName | JSONVar [FIELDS fieldlist] <br>
&nbsp;&nbsp;&nbsp;&nbsp;[SCOPE] [FOR lExpression1] [WHILE lExpression2]<br>
&nbsp;&nbsp;&nbsp;&nbsp;[IN nWorkArea | cAlias]<br>


### Remarks
Updates the fields from an array or JSON string.<br><br>

### Parameters
**ArrayName**<br>
An array containing values to be used in the REPLACE statement.  A two-dimensional array is treated as a single dimensional array.<br>

<br>**JSONVar**
A character variable containing a JSON string that may contain one or more rows, but only the first JSON row is used.  <br>

**FIELDS FieldList**<br>
An optional list of fields to update using the contents of the array.<br>

**Scope**
Specifies the range of records to use.  Only records that fall within the scope are used.  Scope clauses are: ALL, NEXT nRecords, RECORD nRecordNo, REST, and TOP nRecords.  The default scope is the current record.<br>

**FOR lExpr1**<br>
Logical expression used to filter what records are used.<br>

**WHILE lExpr2**<br>
Logical expression limiting the records used in AVERAGE while the expression is true.<br><br>


 
### Example
>`* Demonstrate REPLACE FROM`<br>
>`CLEAR ALL`<br>
>`CLOSE ALL`<br>
>`SET CONSOLE ON`<br>
>`ACTIVATE CONSOLE`<br>
>`CLEAR`<br>
>
>`DIMENSION aRec[3]`<br>
>`aRec[1]='John Smith'`<br>
>`aRec[2]=30`<br>
>`aRec[3]='R'`<br>
>
>`CREATE TABLE TEST1 (Name C(20), Age I)`<br>
>`APPEND BLANK`<br>
>`REPLACE FROM ARRAY`<br>
>
>`APPEND BLANK`<br>
>`JSONStr=[{"Name":"Jane Doe", "Age":28, "Balance":147.18}]`<br>
>`REPLACE FROM JSONStr`<br>



### Note
If the array has more elements than the list of fields to replace, the extra elements are ignored.  If a two-dimensional array contains 6 elements and the REPLACE statement has four fields, then the first four elements in the two-dimensional array are used.<br>

If the number of fields to replace is greater than the number of elements in the array, the extra fields are not updated.<br>

If an array element data type is not compatible with the data type of the corresponding field, an error is generated.<br>

Arrays are limited to available memory.<br>

Only matching field names are used when updating the fields in the REPLACE statement.<br><br>


### See Also
[[GATHER]] Command<br>
[[INSERT]] Command<br>
[[SCATTER]] Command<br>
[[JAXBase Concepts: Scope Clauses]]<br>
