LOCATE [FOR lExpression1] [Scope] [WHILE lExpression2] [IN nExpr | cAlias [SESSION nDataSession]]<br>

### Remarks
Starting at the top of the file, sequentially searching for the first record that matches the logical expressions.  Works only on the table in the current work area.<br><br>

### Abbreviation
LOC<br><br>

### Parameters
**FOR lExpression**<br>
Expression is used to locate the record that matches the logical expression.  Expressions are case-sensitive unless you take steps to make it case-insensitive.<br>

**SCOPE**<br>
Specifies the range of records to use.  Only records that fall within the scope are located.  Scope clauses: ALL, NEXT nRecords, RECORD nRecordNo, and REST.  The default scope is ALL.<br>

**WHILE lExpression**<br>
LOCATE will continue to search as long as this condition is true.<br>

**IN nExpr | cAlias [OF nDataSession]** (Version 0.6)<br>
LOCATE can optionally look in a different data session and work area. <br><br>

### Example
>`SET TALK OFF`<br>
>`CLOSE DATABASES`<br>
>`USE customers  && Open Customer table`<br>
>
>`STORE 0 TO gnCount`<br>
>
>`LOCATE FOR ALLTRIM(UPPER(customers.country)) = 'CANADA' `<br>
>
>`DO WHILE FOUND( )`<br>
>`   gnCount = gnCount + 1`<br>
>`   ? company,address,city,country`<br>
>`   CONTINUE`<br>
>`ENDDO`<br>
>
>`? 'Total companies: '+ LTRIM(STR(gnCount))`<br><br>

 
### Note
The table does not require an index.  If an index is active, it will search the records in the order indicated by the index. <br>

LOCATE without a FOR expression will start at the first logical record of the table.<br>

If a match is not found, the record position is placed after the end of the table and RECNO() returns the number of records+1, FOUND() returns .F. (false), EOF() returns .T. (true).  You can issue a CONTINUE command after a successful LOCATE to attempt to find the next matching record.<br>

If you issue a CONTINUE after a failed LOCATE, FOUND() will return false (.F.), EOF will return true (.T.), and the record pointer will be set past the last logical record.<br>

LOCATE is specific to the current work area if the IN clause is not included.<br>

If the IN clause is included, LOCATE will change the work area during the execution of the command which may affect the FOR and WHILE expressions, but current data session and work area is in control after the LOCATE executes.<br><br>

### See Also
[[CONTINUE]] Command<br>
[[EOF()]] Function<br>
[[FOUND()]] Function<br>
[[INDEXSEEK()]] Function<br>
[[RECNO()]] Function<br>
[[SEEK]] Command<br>
[[SEEK()]] Function<br>
[[JAXBase Concepts: Scope Clauses]]<br>
