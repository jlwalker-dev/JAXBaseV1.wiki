DATE([nYear, nMonth, nDay])


Remarks
Returns the operating system Date value or creates a Y2K compliant Date value.

Parameters
nYear
A numeric value between 1 and 9999.

nMonth
A numeric value between 1 and 12 for month.

nDay
A numeric value for the date between 1 and 31.

Example
* Demonstrate 
CLEAR ALL
CLOSE ALL
SET DATE TO AMERICAN
SET CONSOLE ON
ACTIVATE CONSOLE
CLEAR

? DATE()		&& Returns today's date
? Date(2005,12,31)	&& Returns 12/31/2005


Return Value
Date value type

Note
If the combined year, month, and day values do not combine into a valid date (example: 02/31/2025) then a blank date ({  /  /    }) is returned.

See Also
CTOD() Function
DATETIME() Function
DTOC() Function
SET CENTURY Command
SET DATE Command
