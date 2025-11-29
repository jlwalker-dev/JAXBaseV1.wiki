DATETIME([nYear, nMonth, nDay [,nHours [,nMinutes , nSeconds]]]])


Remarks
Returns the operating system DateTime value or creates a Y2K compliant DateTime value.

Parameters
nYear
A numeric expression that evaluates to 1 and 9999 representing year.

nMonth
A numeric expression that evaluates to 1 and 12 representing month.

nDay
A numeric expression that evaluates to 1 and 31 representing day of month.

nHours
A numeric expression that evaluates to 0 through 23 representing the hour in military time.

nMinutes
A numeric expression that evaluates to 0 through 59 representing minutes.

nSeconds
A numeric expression that evaluates to 0 through 59 representing seconds.

Example
* Demonstrate 
CLEAR ALL
CLOSE ALL
SET DATE TO AMERICAN
SET HOUR TO 12
SET CONSOLE ON
ACTIVATE CONSOLE
CLEAR

? DATETIME()				&& Returns current DateTime from the operating system
? DATETIME(2005,12,31,23,59,59})	&& Returns 12/31/2005 11:59:59 PM

Return Value
DateTime value type

Note
If the combined values do not correspond to a valid DateTime value, then a blank DateTime value ({//::}) is returned.

 
See Also
CTOT( ) Function
DATE( ) Function
DTOT( ) Function
HOUR( ) Function
SEC( ) Function
SECONDS( ) Function
SET DATE Command
SET HOUR Command
SET SECONDS Command
SET SYSFORMATS Command
TIME( ) Function
TTOC( ) Function
TTOD( ) Function
