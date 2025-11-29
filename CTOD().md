CTOD(cExpression)


Remarks
Convert a character date expression to a Date data type.

Parameters
cExpression
Character expression in a recognized Date format.  See How JAXBase Handles Dates.

Example
* Demonstrate 
CLEAR ALL
CLOSE ALL
SET EXCLUSIVE ON
SET CONSOLE ON
SET STRICTDATE TO 0
ACTIVATE CONSOLE
CLEAR

cDate="09/05/2025"
? CTOD(cDate)
? CMONTH(CTOD(cDate))
? CTOD("09-05-2025")
? CTOD("2025-09-05")

SET DATE TO BRITISH
? CMONTH(CTOD("05-09-2025"))


Return Value
Date

Note
If an invalid date expression is encountered, a blank date value {  /  /    } is returned.

See Also
DATE() Function
DATETIME() Function
CMONTH() Function
SET DATE Command
SET STRICTDATE Command
