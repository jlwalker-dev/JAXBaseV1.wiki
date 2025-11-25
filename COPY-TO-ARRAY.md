COPY TO ARRAY ArrayName [FIELDS cFieldList | FIELDS LIKE cSkeleton | FIELDS EXCEPT cSkeleton] <br>
&nbsp;&nbsp;&nbsp;[Scope] [FOR lExpression1] [WHILE lExpression2]<br>


### Status
Slated for Version 1<br>

### Remarks
Copy fields from records that fit the scope and logical expressions to an array.<br>

### Parameters
**ArrayName**<br>
Name of array to create.<br>

**FIELDS FieldList**<br>
Specifies the fields to populate from the array.<br>

**FIELDS LIKE**<br>
Specifies a field skeleton where matching fields are populated from the array.<br>

**FIELDS EXCEPT**<br>
Specifies fields to skip when populating from an array<br>

**Scope**<br>
Specifies the range of records to use.  Only records that fall within the scope are used.  Scope clauses are: ALL, NEXT nRecords, RECORD nRecordNo, REST, and TOP nRecords.  The default scope is ALL.<br>

**FOR lExpr1**<br>
Logical expression used to filter what records are used.<br>

**WHILE lExpr2**<br>
Logical expression limiting the records used in AVERAGE while the expression is true.<br>

### Example
>`* Demonstrate COPY TO ARRAY`<br>
>`CLEAR ALL`<br>
>`CLOSE ALL`<br>
>`SET CONSOLE ON`<br>
>`ACTIVATE CONSOLE`<br>
>`CLEAR`<br>
>
>`USE (_JAXFolder+"data\polldata")`<br>
>`COPY TOP 10 TO ARRAY aTop10`<br>
>`DISPLAY MEMORY LIKE aTOP10`<br>

 
### Note
If ArrayName does not exist, it will be created with the corresponding number of columns and rows.  If the ArrayName exists, it will be overwritten.  If no records fit the parameters, then the ArrayName is not created or altered.<br>

The number of rows you can create in an array is subject to memory.<br>

### See Also
[[APPEND FROM ARRAY]] Command<br>
[[DIMENSION]] Command<br>
[[GATHER]] Command<br>
[[STORE]] Command<br>
[[JAXBase Concepts: Scope Clauses]]<br>

