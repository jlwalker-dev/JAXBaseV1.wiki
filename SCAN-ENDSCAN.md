SCAN [Scope] [FOR lExpression1] [WHILE lExpression2]
   [Commands]
   [LOOP]
   [EXIT] 
ENDSCAN


Status
Slated for Version 0.8

Remarks
The SCAN command starts at the top of the table in the current work area and executes the commands between it and the ENDSCAN, as long as the FOR and WHILE expressions, if present, evaluate to True (.T.).  When the ENDSCAN is reached, the record pointer advances one record and as long as the FOR and WHILE statements allow and the end of the file is not reached, the process continues to loop through the commands.

Parameters
Scope
Specifies a range of records to be scanned and only the records within the range are included. The valid scope clauses are: ALL, NEXT nRecords, RECORD nRecordNumber, REST, and TOP nRecords.  The Scope allows you to limit the number of records processed.

FOR
A logical expression that must be evaluated to True (.T.) for the current record to be processed by the block of code.  If the FOR command is not present, it is assumed to be True (.T.).

WHILE
A logical expression that must be evaluated to True (.T.) for processing to continue.  If the expression evaluates to False (.F.) then control passes to the command after the ENDSCAN.

Example
* Demonstrate CALCULATE
CLEAR ALL
CLOSE ALL
SET CONSOLE ON
ACTIVATE CONSOLE
CLEAR
USE (_JAXFolder+"data\polldata")

a=0
SCAN FOR PRECINCT=203
	a=a+1
ENDSCAN

? a,"records counted"


 
Note
Both the FOR and WHILE commands are evaluated each time the SCAN command is processed.
ALL is the default SCOPE value one is not provided.
When the ENDSCAN command is executed, the table that was current when entering the SCAN/ENDSCAN loop is reselected, and the record pointer advanced, before passing control back to the SCAN command.

See Also
DO CASE/ENDCASE Command
DO/UNTIL Command
DO WHILE/ENDDO Command
FOR EACH/ENDFOR Command
FOR/ENDFOR Command
JAXBase Concepts: Scope Clauses
