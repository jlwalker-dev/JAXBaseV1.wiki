SCAN [Scope] [FOR lExpression1] [WHILE lExpression2]<br>
&nbsp;&nbsp;&nbsp;&nbsp;[Commands]<br>
&nbsp;&nbsp;&nbsp;&nbsp;[LOOP]<br>
&nbsp;&nbsp;&nbsp;&nbsp;[EXIT] <br>
ENDSCAN<br><br>

### Remarks
The SCAN command starts at the top of the table in the current work area and executes the commands between it and the ENDSCAN, as long as the FOR and WHILE expressions, if present, evaluate to True (.T.).  When the ENDSCAN is reached, the record pointer advances one record and as long as the FOR and WHILE statements allow and the end of the file is not reached, the process continues to loop through the commands.<br><br>

### Parameters
**Scope**<br>
Specifies a range of records to be scanned and only the records within the range are included. The valid scope clauses are: ALL, NEXT nRecords, RECORD nRecordNumber, REST, and TOP nRecords.  The Scope allows you to limit the number of records processed.<br>

**FOR**<br>
A logical expression that must be evaluated to True (.T.) for the current record to be processed by the block of code.  If the FOR command is not present, it is assumed to be True (.T.).<br>

**WHILE**<br>
A logical expression that must be evaluated to True (.T.) for processing to continue.  If the expression evaluates to False (.F.) then control passes to the command after the ENDSCAN.<br><br>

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

When the ENDSCAN command is executed, the table that was current when entering the SCAN/ENDSCAN loop is reselected, and the record pointer advanced, before passing control back to the SCAN command.<br><br>

### See Also
[[DO CASE/CASE/OTHERWISE/ENDCASE]] Command<br>
[[DO/UNTIL]] Command<br>
[[DO WHILE/ENDDO]] Command<br>
[[FOREACH/ENDFOR]] Command<br>
[[FOR/ENDFOR]] Command<br>
[[JAXBase Concepts: Scope Clauses]]<br>
