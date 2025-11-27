THROW nError [, cMessage]


Status
Slated for Version 1.0
Remarks
Allows you to create a custom error message.

Parameters
nError
Numeric expression between 0 and 999 or 7000 and 7999.

cMessage
Character expression containing the user defined message.

Example
* Demonstrate
CLEAR ALL
CLOSE ALL
SET CONSOLE ON
ACTIVATE CONSOLE
CLEAR

TRY
	THROW 0, "TEST ERROR"
CATCH TO loErr
	? loErr.ErrorNo,loErr.Message
ENDTRY


Note
If the nError is less than 1000 then 7000 is added to it and the result is a user defined error between 7000 and 7999.  If nError is not less than 1000 or between 7000 and 7999, a "Value or index is out of range" error is generated.

The original values in nError and cMessage are written out to the log file, if it's active.

See Also
ON ERROR Command
TRY/CATCH/FINALLY/ENDTRY Command
ERROR Event
