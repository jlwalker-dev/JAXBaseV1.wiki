ASESSIONS(ArrayName)


Remarks
Returns an array of active data sessions IDs.

Parameters
ArrayName
Name of the array into which ASESSIONS() will place the session IDs.  Returns the number of elements created, which will always be at least 1 since Data Session 1 cannot be closed.

Example
* Demonstrate ASCAN()
CLEAR ALL
CLOSE ALL
SET CONSOLE ON
ACTIVATE CONSOLE

SELECT DATASESSION 2
SELECT DATASESSION 3

ASESSIONS(laDataSessions)
DISP MEMO LIKE laDataSessions

? 
CLOSE DATASESSION 3

ASESSIONS(laDataSessions)
DISP MEMO LIKE laDataSessions


Return Value
Numeric

Note
If the array name does not exist, it will be created.  If the array name already exists, it will be overwritten and the corresponding number of rows created, or 0 if none were created.  If no rows are created, the array will not be created, and if the array name already exists, it will not be changed.

See Also
SELECT DATASESSION Command
CLOSE DATASESSION Command
JAXBase Data Sessions
