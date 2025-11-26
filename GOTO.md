GOTO TOP | BOTTOM | nExpression [IN nWorkArea | cAlias [SESSION nSessionID]]<br>


### Remarks
Moves the table or cursor record pointer to the indicated physical record.<br><br>

### Parameters
**TOP**<br>
Literal indicating the first record of the table or cursor.<br>

**BOTTOM**<br>
Literal indicating the last record of the table or cursor.<br>

**nExpression**<br>
Numeric value indicating where to set the record pointer.<br>

**IN nWorkArea | cAlias**<br>
Table or alias indicating which table or cursor to use.<br>

**SESSION nSessionID**<br>
Numeric expression indicating which data session to use.<br><br>


### Example
>`* Demonstrate GOTO`<br>
>`CLEAR ALL`<br>
>`CLOSE ALL`<br>
>`SET CONSOLE ON`<br>
>`ACTIVATE CONSOLE`<br>
>`CLEAR`<br>
>
>`USE (_JAXFolder+"data\polldata")`<br>
>`rec=15`<br>
>`GOTO rec`<br>
>`BROWSE`<br>


 
### Note
If nExpression is less than 1 or greater than the number of records in the table, an error is generated.<br>

Issuing TOP moves the record pointer to the top of the table.  <br>

Issuing BOTTOM moves the record pointer to the bottom of the table.<br>

If there is an active index, TOP and BOTTOM move to the respective top and bottom of the sorted table.<br>

If there is no table open in the indicated work area or the alias is not found, an error is generated.<br>


### See Also
[[SET INDEX]] Command<br>
[[SKIP]] Command<br>
[[USE]] Command<br>
