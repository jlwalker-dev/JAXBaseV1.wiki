COUNT [SCOPE] [FOR lExpression1] [WHILE lExpression2] TO Var<br>


### Remarks
The COUNT command counts the number of matching records within the scope and returns the value to Var.  If no records match, the variable is set to 0.00.<br>

### Parameters
**Scope**<br>
Specifies a range of records to be scanned, and only the records within the range are included. The valid scope clauses are: ALL, NEXT nRecords, RECORD nRecordNumber, REST, and TOP nRecords.  The Scope allows you to limit the number of records processed.<br>

**FOR lExpression1**
A logical expression that must be evaluated to True (.T.) for the current record to be processed by the block of code.  If the FOR command is not present, it is assumed to be True (.T.).<br>

**WHILE lExpression2**<br>
A logical expression that must be evaluated to True (.T.) for processing to continue.  If the expression evaluates to False (.F.) then control passes to the command after the ENDSCAN.<br>

**TO Var**<br>
Character literal representing the variable name to which the count is saved.<br>

### Example
>`* Demonstrate CALCULATE`<br>
>`CLEAR ALL`<br>
>`CLOSE ALL`<br>
>`SET CONSOLE ON`<br>
>`ACTIVATE CONSOLE`<br>
>`CLEAR`<br>
>`USE (_JAXFolder+"data\polldata")`<br>
>
>`a=0`<br>
>`SCAN FOR PRECINCT=203`<br>
>`	a=a+1`<br>
>`ENDSCAN`<br>
>
>`? a,"records counted"`<br>


 
### Note
Both the FOR and WHILE commands are evaluated each time the SCAN command is processed.<br>

ALL is the default SCOPE value, one is not provided.<br>

When the ENDSCAN command is executed, the table that was current when entering the SCAN/ENDSCAN loop is reselected, and the record pointer advanced, before passing control back to the SCAN command.<br>

### See Also
[[TOTAL]] Command<br>
[[JAXBase Concepts: Scope Clauses]]<br>
