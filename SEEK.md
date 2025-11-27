SEEK eExpression <br>
&nbsp;&nbsp;&nbsp;&nbsp;[ORDER nIndexNumber | cIndexName] [ASCENDING | DESCENDING] <br>
&nbsp;&nbsp;&nbsp;&nbsp;[IN nWorkArea | cAlias] [SESSION nSession]<br>


### Remarks
SEEK uses an index to search for the expression in the indicated work area or table alias.<br>

### Parameters
**eExpression**<br>
Expression matching the controlling index key.<br>

**ORDER nIndexNumber  | cIndexName**<br>
Numeric or character literal indicating the index number from the current index list or index name.<br>

**ASCENDING | DESCENDING**<br>
ASCENDING is the default sort order, DESCENDING sets the sort order in revers.<br>

**IN nWorkArea | cAlias**<br>
Numeric work area literal or character literal for alias name of table to use.<br>

**SESSION nSession**<br>
Numeric data session ID<br><br>

### Example
>`* Demonstrate SEEK`<br>
>`CLEAR ALL`<br>
>`CLOSE ALL`<br>
>`SET CONSOLE ON`<br>
>`ACTIVATE CONSOLE`<br>
>`CLEAR`<br>
>
>`USE (_JAXFolder+"data\polldata")`<br>
>`SEEK 203 ORDER PoolData_Precinct`<br>
>`BROWSE`<br><br>

### Note
If the indicated cIndexName is not in the index list, an attempt will be made to find it in the JAXBase path list and open it.  Failing that, an error is generated.<br>

If the ORDER parameter is omitted, the current controlling index is used.<br>

If the IN parameter is omitted, the current work area is used.<br>

If there is no table open in the specified work area or the alias is not found, an error is generated.<br><br>


### See Also
[[INDEX]] Command<br>
[[SEEK()]] Function<br>
[[USE]] Command<br>
