SELECT nExpr|cExpr SESSION nExpr<br>

### Remarks
Selects the requested workarea or data session.  Both work areas and data sessions are represented with a positive integer value.  <br><br>

### Abbreviation
SEL<br>

### Parameters
**cExpr**<br>
Specifies a work area alias if using the letters A through J, which represent work areas 1 through 10, otherwise it looks for an open table with the specified alias name.  If not found, it will throw an error. If you want to use a character variable or expression, then you will need to surround it with parentheses.<br>


>`* Two ways to select the workarea containing a table with an alias of MYTABLE`<br>
>`SELECT MyTable	&& Alias literal`<br>
>
>`A=”MYTABLE”`<br>
>`SELECT (A)		&& Alias expression`<br>
>`SELECT (i+1)		&& Work area ID expression`<br>

**SESSION nExpr**<br>
When included, directs the selection of a data session by numeric ID.  If omitted, the numeric work area ID in the current data session is selected.  <br>

**nExpr**<br>
Selects the work area based on the positive integer number.  If using an expression like SELECT 10 then work area 10 is selected, but if you use a math expression or variable, then you need to surround it with parenthesis indicating it is an expression to be computed.<br>

>`* Two ways to select work area 4`<br>
>`SELECT 4	&& Integer literal`<br>
>
>`A=4`<br>
>`SELECT (a)	&& Integer expression`<br>

 
### Note
Traditional xBase systems limit the number of open work areas in a data session to 32767, but JAXBase limits it to available memory, with a maximum ID of 9007199254740992.  JAXBase does not initialize a work area or data session until it is selected.  <br>

When you select or otherwise move to a work area or data session, it is initialized and takes up memory space.  The following code snippet demonstrates the issue:<br>

>`* Initializes 255 work areas needlessly takes`<br>
>`* up memory space for 255 work areas`<br>
>`FOR I=1 to 255`<br>
>`	SELECT (i)`<br>
>`ENDFOR`<br>

When a table or cursor is closed, most of the memory in use is released, but the initializing information remains.  There is no way to release that memory in data session 1 without ending the application or executing a CLEAR ALL or CLOSE ALL command.<br>

Data sessions greater than 1 can be CLOSED, releasing the memory it consumed.  When you close a data session, all open databases and tables in that data session are closed.  Issuing CLOSE ALL or CLOSE DATASESSION 1 closes all database connections, tables, and cursors, but the data session will remain open.<br>

Forms that have a private data session will open the lowest available data session ID.  Manually closing a form's data session will potentially generate numerous errors.  Care should be taken to keep track of the data session IDs that you create with SELECT DATASESSION.<br><br>

### See Also
[[SELECT (DBF)]]<br>
[[SELECT (SQL)]]<br>
[[ADATASESSIONS()]] Function<br>
[[ALIAS()]] Function<br>
[[AWORKAREAS()]] Function<br>
[[CLOSE DATASESSION]] Command<br>
[[SELECT()]] Function<br>
