SELECT nExpr|cExpr SESSION nExpr

Remarks
Selects the requested workarea or data session.  Both work areas and data sessions are represented with a positive integer value.  
Abbreviation
SEL

Parameters
cExpr
Specifies a work area alias if using the letters A through J, which represent work areas 1 through 10, otherwise it looks for an open table with the specified alias name.  If not found, it will throw and error. If you want to use a character variable or expression, then you will need to surround it with parentheses.

* Two ways to select the workarea containing a table with an alias of MYTABLE
SELECT MyTable	&& Alias literal

A=”MYTABLE”
SELECT (A)		&& Alias expression
SELECT (i+1)		&& Work area ID expression

SESSION nExpr
When included, directs the selection of a data session by numeric ID.  If omitted, the numeric work area ID in the current data session is selected.  

nExpr
Selects the work area based on the positive integer number.  If using an expression like SELECT 10 then work area 10 is selected, but if you use a math expression or variable, then you need to surround it with parenthesis indicating it is an expression to be computed.
* Two ways to select work area 4
SELECT 4	&& Integer literal

A=4
SELECT (a)	&& Integer expression

 
Note
Traditional xBase systems limit the number of open work areas in a data session to 32767, but JAXBase limits it to available memory, with a maximum ID of 9007199254740992.  JAXBase does not initialize a work area or data session until it is selected.  

When you select or otherwise move to a work area or data session, it is initialized and takes up memory space.  The following code snippet demonstrates the issue:

* Initializes 255 work areas needlessly takes
* up memory space for 255 work areas
FOR I=1 to 255
	SELECT (i)
ENDFOR

When a table or cursor is closed, most of the memory in use is released, but the initializing information remains.  There is no way to release that memory in data session 1 without ending the application or executing a CLEAR ALL or CLOSE ALL command.

Data sessions greater than 1 can be CLOSED, releasing the memory it consumed.  When you close a data session, all open databases and tables in that data session are closed.  Issuing CLOSE ALL or CLOSE DATASESSION 1 closes all database connections, tables, and cursors, but the data session will remain open.

Forms that have a private data session will open the lowest available data session ID.  Manually closing a form's data session will potentially generate numerous errors.  Care should be taken to keep track of the data session IDs that you create with SELECT DATASESSION.

See Also
ADATASESSIONS() Function
ALIAS() Function
AWORKAREAS() Function
CLOSE Command
CLOSE DATASESSION Command
SELECT() Function
