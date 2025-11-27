SORT TO cTable ON FieldName1 [/A | /D] [/C]<br>
&nbsp;&nbsp;&nbsp;&nbsp;[, FieldName2 [/D] [/C] ...]<br>
&nbsp;&nbsp;&nbsp;&nbsp;[Scope] [FOR lExpression1] <br>
&nbsp;&nbsp;&nbsp;&nbsp;[WHILE lExpression2]<br>
&nbsp;&nbsp;&nbsp;&nbsp;[FIELDS FieldList | FIELDS LIKE Skeleton | FIELDS EXCEPT Skeleton]<br>


### Status
Slated for after Version 1.0<br><br>

### Remarks
Sorts the current table or cursor in the specified manner and stores the results to a table.<br><br>

### Parameters
**TO cTable**<br>
Character literal specifying the name of the JAXBase table to save the results.<br>

**ON FieldName1**<br>
Specifies a field to use as a sort key.<br>

**/D [/C]**<br>
Modifies the sort.  /D indicates that the field is to be sorted in descending order.  /C indicates that the field is to be sorted as case insensitive.  If the field is not a character field, /C is ignored.<br>

**Scope**<br>
Specifies the range of records to use.  Only records that fall within the scope are used.  Scope clauses are: ALL, NEXT nRecords, RECORD nRecordNo, REST, and TOP nRecords.  The default scope is ALL.<br>

**FOR lExpr1**<br>
Logical expression used to filter what records are used.<br>

**WHILE lExpr2**<br>
Logical expression limiting the records used in AVERAGE while the expression is true.<br>

**FIELDS FieldList**<br>
Specifies the fields to populate from the array.<br>

**FIELDS LIKE**<br>
Specifies a field skeleton where matching fields are populated from the array.<br>

**FIELDS EXCEPT**<br>
Specifies fields to skip when populating from an array<br>
 
### Example
>`* Demonstrate SORT`<br>
>`CLEAR ALL`<br>
>`CLOSE ALL`<br>
>`SET CONSOLE ON`<br>
>`ACTIVATE CONSOLE`<br>
>`CLEAR`<br>
>
>`USE (_JAXFolder+"data\polldata")`<br>
>`SORT TO P203 ON Party /D, Precinct FOR Precinct=203`<br>
>`USE P203`<br>
>`BROWSE`<br>


### Note
You cannot sort on a MEMO, GENERAL, or BLOB field.<br>

FieldName cannot be an expression.  It must be a field name.<br>

The SORT command is quite slow compared to using indexes.<br>

### See Also
[[BROWSE]] Command<br>
[[JAXBase Concepts: Using Indexes]]<br>
[[JAXBase Concepts: Scope Clauses]]<br>


