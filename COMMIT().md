COMMIT()<br>

### Remarks
Attempts to commit the current SQL database transaction.  Returns a logical true (.T.) if successful.<br><br>

### Return Value
Logical<br><br>

### Note
If there is no open transaction in the current workarea, an error will be generated.  COMMIT() will work against a SQL table that was opened under an OPEN DATABASE or using a SQL class.<br>

COMMIT() returns logical true (.T.) if successful and false (.F.) if not.  <br>

COMMIT() may encounter an error during the process, but it is recorded rather than interrupting the program flow.  You can use the AERROR() or the SQL class Error() function to discover the reason for the failure.<br>

Under most circumstances, a failed commit can be tried again if the problem is fixed.  Otherwise, you need to ROLLBACK() the transaction.  <br>

If an ENDTRANSACTION is encountered and the transaction is still open, a COMMIT() will be attempted and if it fails, an error is generated.<br><br>

### See Also
[[BEGIN TRANSACTION]] Command<br>
[[ENDTRANSACTION]] Command<br>
[[OPEN DATABASE]] Command<br>
[[ROLLBACK()]] Function<br>
[[SQL Class]]<br>
