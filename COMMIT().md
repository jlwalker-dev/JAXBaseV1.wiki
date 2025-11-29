COMMIT()


Status
Slated for Version 0.8

Remarks
Attempts to commit the current SQL database transaction.  Returns a logical true (.T.) if successful.

Return Value
Logical

Note
If there is no open transaction in the current workarea, an error will be generated.  COMMIT() will work against a SQL table that was opened under an OPEN DATABASE or using a SQL class.

COMMIT() returns logical true (.T.) if successful and false (.F.) if not.  

COMMIT() may encounter an error during the process, but it is recorded rather than interrupting the program flow.  You can use the AERROR() or the SQL class Error() function to discover the reason for the failure.

Under most circumstances, a failed commit can be tried again if the problem is fixed.  Otherwise, you need to ROLLBACK() the transaction.  

If an ENDTRANSACTION is encountered and the transaction is still open, a COMMIT() will be attempted and if it fails, an error is generated.

See Also
BEGIN TRANSACTION Command
ENDTRANSACTION Command
OPEN DATABASE Command
ROLLBACK()
SQL Class
