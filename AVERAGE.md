AVERAGE ExprList [Scope] [FOR lExpr1] [WHILE lExpr2] TO VarList | TO ARRAY ArrayName [ADDITIVE] [IN nWorkArea | cAlias] <br>


### Remarks
Takes the averages of the ExprList and puts them into VarList or an array.<br>

### Abbreviation
AVER<br>

### Parameters
**ExprList**<br>
Comma delimited list of expression to use when creating the averages to place into VarList.<br>

**Scope**<br>
Specifies the range of records to use.  Only records that fall within the scope are used.  Scope clauses are: ALL, NEXT nRecords, RECORD nRecordNo, REST, and TOP nRecords.  The default scope is ALL.<br>

**FOR lExpr1**<br>
Logical expression used to filter what records are used.<br>

**WHILE lExpr2**<br>
Logical expression limiting the records used in AVERAGE while the expression is true.<br>

**TO VarList**<br>
Character literal list of variable names that will receive the averages.<br>

**TO ArrayName [ADDITIVE]**<br>
Character literal of array name to create or append to if ADDITIVE is provided.<br>

**IN nWorkArea | cAlias**<br>
Numeric work area literal or character literal for alias name of table to use.<br>

 
### Example
>`* Demonstrate AVERAGE`<br>
>`CLEAR ALL`<br>
>`CLOSE ALL`<br>
>`SET CONSOLE ON`<br>
>`ACTIVATE CONSOLE`<br>
>`CLEAR`<br>
>`USE (_JAXFolder+"data\polldata")`<br>
><br>
>`* Using a unique numeric literal as one of the expressions provides an`<br>
>`* identifier for each result row. If there are no matching records, all `<br>
>`* non-literal numeric expressions will return 0.00 as their result.`<br>
>`AVERAGE 1,age TO ARRAY aVoteAge for Precinct=203 AND Party="I"`<br>
>`AVERAGE 2,age to ARRAY aVoteAge ADDITIVE for Precinct=203 AND Party="D"`<br>
>`AVERAGE 3,age to ARRAY aVoteAge ADDITIVE for Precinct=203 AND Party="R"`<br>
><br>
>`DISPLAY MEMO LIKE aVoteAge`<br>


### Note
When saving to an array, if the array does not exist, it is created.  If it does exist, it is overwritten with the corresponding number of elements.  If ADDITIVE keyword is included, then the array is appended with a new row.  If the number of expressions does not match the existing array column count, an error is generated.  If there are no results, the array is updated numeric literals and any non-literal expressions are set to 0.00.<br>

ADDITIVE should not be in the first of a series of AVREAGE statements.<br>

If saving to a variable list, values are returned even if there are no matching records, in which case 0.00 is filled in for any non-literal numeric expression.<br>

### See Also
[[CALCULATE]] Command<br>
[[COUNT]] Command<br>
[[SUM]] Command<br>
[[TOTAL]] Command<br>
[[JAXBase Concepts: Arrays, Variables, and Objects]]<br>
[[JAXBase Concepts: Scope Clauses]]<br>
