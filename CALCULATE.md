CALCULATE eExpressionList [Scope] [FOR lExpression1] [WHILE lExpression2] [TO VarList | TO ARRAY ArrayName][ADDITIVE] [IN nWorkArea | cTableAlias]<br>


### Remarks
Takes the averages of the ExprList and puts them into VarList or an array.<br>

### Abbreviation
CALC<br>

### Parameters
ExprList
Comma-delimited list of CALCULATE expressions to use when creating the averages to place into VarList.  The list of valid CALCULATE expressions is as follows.<br>

Expression | Result   Type | Description
-- | -- | --
AVE(nExpression) | Numeric | Gets the average of the numeric expression
CNT() | Numeric | Counts the number of records selected
MAX(eExpression) | JAXBase data type | Returns the maximum value of the expression
MIN(eExpression) | JAXBase data type | Returns the minimum value of the expression
NPV(nExpr1, nExpr2[, nExpr3]) | Numeric | Computes the net present value of the series
STD(nExpression) | Numeric | Computes the standard deviation
SUM(nExpression) | Numeric | Sums the values of the series
VAR(nExpression) | Numeric | Calculates the variance of the series

<br>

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
>`* Demonstrate CALCULATE`<br>
>`CLEAR ALL`<br>
>`CLOSE ALL`<br>
>`SET CONSOLE ON`<br>
>`ACTIVATE CONSOLE`<br>
>`CLEAR`<br>
>`USE (_JAXFolder+"data\polldata")`<br>
><br>
>`* Using the MIN or MAX of a unique numeric literal as one of the `<br>
>`* expressions will provide an identifier for each result row. If`<br> 
>`* there are no matching records, all non-literal numeric`<br> 
>`* expressions will return 0.00 as their result.`<br>
>`CALCULATE MIN("I"),AVE(age),CNT(Party) TO ARRAY aVoteAge for Precinct=203 AND Party="I"`<br>
>`CALCULATE MIN("D"),AVE(age),CNT(Party) to ARRAY aVoteAge ADDITIVE for Precinct=203 AND Party="D"`<br>
>`CALCULATE MIN("R"),AVE(age),CNT(Party) to ARRAY aVoteAge ADDITIVE for Precinct=203 AND Party="R"`<br>
><br>
>`DISPLAY MEMO LIKE aVoteAge`<br>

<br>

### Note
When saving to an array, if the array does not exist then it is created.  If it does exist, it is overwritten with the corresponding number of elements.  If ADDITIVE keyword is included, then the array is appended with a new row.  If the number of expressions does not match the existing array column count, an error is generated.  If there are no results, the array is updated with non-literal expressions set to 0.00.<br>

ADDITIVE should not be in the first of a series of CALCULATE statements.<br>

If saving to a variable list, values are returned even if there are no matching records, in which case 0.00 is filled in for any non-literal numeric expression.<br>

### See Also
[[AVERAGE]] Command<br>
[[COUNT]] Command<br>
[[SUM]] Command<br>
[[TOTAL]] Command<br>
[[JAXBase Concepts: Arrays, Variables, and Objects]]<br>
[[JAXBase Concepts: Scope Clauses]]<br>
