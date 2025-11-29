CTOT(cExpression)


Remarks
Convert a character date expression to a DateTime data type.

Parameters
cExpression
Character expression in a recognized DateTime format.  See How JAXBase Handles Dates.

Example
* Demonstrate 
CLEAR ALL
CLOSE ALL
SET EXCLUSIVE ON
SET CONSOLE ON
SET STRICTDATE TO 0
SET HOURS TO 12
SET DATE TO AMERICAN
ACTIVATE CONSOLE
CLEAR

cDate="09/05/2025"
? CTOT(cDate)				&& Displays 09-05-2025 12:00:00 AM
? CMONTH(CTOT(cDate))		&& Displays September
? CTOT("09-05-2025 00:14:16")	&& Displays 09-05-2025 12:14:16 AM
? CTOT("2025-09-05 14:16:18")	&& Displays 09-05-2025 02:16:18 PM

SET DATE TO BRITISH
? CMONTH(CTOT("05-09-2025 12:05:00 AM"))	&& Displays September


Return Value
Date

Note
If an invalid date expression is encountered, a blank date value {//::} is returned.

Times are expressed in 12 or 24 hour format, depending on the SET TIME command.  However, if a DateTime expression does not end in AM or PM, the time portion is automatically considered to be 24 hour (military) format.

See Also
DATE() Function
DATETIME() Function
CMONTH() Function
SET DATE Command
SET STRICTDATE Command
