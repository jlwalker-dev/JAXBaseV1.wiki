BLANK [FIELDS FieldList] [Scope] [FOR lExpression1] [WHILE lExpression2] [IN nWorkArea | cTableAlias] [SESSION nSession]


### Status
Slated for Version 0.8<br>

### Remarks
Blanks all fields in a DBF if a field list is not specified. <br> 

### Parameters
FIELDS<br>

**Scope**<br>
Specifies the range of records to use.  Only records that fall within the scope are used.  Scope clauses are: ALL, NEXT nRecords, RECORD nRecordNo, REST, and TOP nRecords.  The default scope is ALL.<br>

**FOR lExpr1**<br>
Logical expression used to filter what records are used.<br>

**WHILE lExpr2**<br>
Logical expression<br>

**IN nWorkArea | cAlias**<br>
Numeric work area literal or character literal for alias name of table to use.<br>

**SESSION**
Numeric data session expression for target data session.<br><br>

### Example
>`Demonstrate BLANK`<br>



### Note
AUTOINC fields are never altered by the BLANK command.<br>

If you execute BLANK with a SCOPE when a CANDIDATE index is open, you risk generating an error.<br>

If a scope is not specified, then only the current record is affected.<br>

### See Also
[[APPEND]] Command<br>
[[EMPTY()]] Function<br>
[[ISBLANK()]] Function<br>
[[REPLACE]] Command<br>
[[INDEX]] Command<br>
[[JAXBase Concepts: Scope Clauses]]<br>

