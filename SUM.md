SUM [ExprList] [Scope] [FOR lExpr1] [WHILE lExpr2] 
[TO VarList | TO ARRAY ArrayName][ADDITIVE]
[IN nWorkArea | cTableAlias]
         
             
Remarks
Takes the averages of the ExprList and puts them into VarList or an array.

Parameters
ExprList
Comma delimited list of expression to use when creating the averages to place into VarList.

Scope
Specifies the range of records to use.  Only records that fall within the scope are used.  Scope clauses are: ALL, NEXT nRecords, RECORD nRecordNo, REST, and TOP nRecords.  The default scope is ALL.

FOR lExpr1
Logical expression used to filter what records are used.

WHILE lExpr2
Logical expression limiting the records used in AVERAGE while the expression is true.

TO VarList
Character literal list of variable names that will receive the averages.

TO ArrayName [ADDITIVE]
Character literal of array name to create or append to if ADDITIVE is provided.

IN nWorkArea | cAlias
Numeric work area literal or character literal for alias name of table to use.

Example
* Demonstrate AVERAGE
CLEAR ALL
CLOSE ALL
SET CONSOLE ON
ACTIVATE CONSOLE
CLEAR
USE (_JAXFolder+"data\polldata")

* If there are no matching records, all non-literal numeric 
* expressions will return 0.00 as their result.
SUM age TO ARRAY aVoteAge for Precinct=203 AND Party="I"
SUM age to ARRAY aVoteAge ADDITIVE for Precinct=203 AND Party="D"
SUM age to ARRAY aVoteAge ADDITIVE for Precinct=203 AND Party="R"

DISPLAY MEMO LIKE aVoteAge

Note
When saving to an array, if the array does not exist then it is created.  If it does exist, it is overwritten with the corresponding number of elements.  If ADDITIVE keyword is included, then the array is appended with a new row.  If the number of expressions does not match the existing array column count, an error is generated.  If there are no results, the array is updated numeric literals and any non-literal expressions are set to 0.00.

ADDITIVE should not be in the first of a series of SUM statements.

If saving to a variable list, values are returned even if there are no matching records, in which case 0.00 is filled in for any non-literal numeric expression.

See Also
AVERAGE Command
CALCULATE Command
COUNT Command
TOTAL Command
JAXBase Concepts: Arrays, Variables, and Objects
JAXBase Concepts: Scope Clauses
