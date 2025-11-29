ERROR()


Remarks
Returns the last program error captured by JAXBase.  An ON ERROR, TRY…CATCH, or Error method must be active to be able to use the ERROR() function.

Example
* Demonstrate ERROR()
CLEAR ALL
CLOSE ALL
SET EXCLUSIVE ON
SET CONSOLE ON
ACTIVATE CONSOLE
CLEAR

TRY
	ERROR 10
CATCH
	? ERROR()
ENDTRY


Return Value
Numeric

Note
ERROR() returns the error number and MESSAGE() returns the error text related to the error.

ERROR() is reset by RETURN or RETRY.

See Also
ON ERROR Command
TRY/CATCH Command
ERROR Method
