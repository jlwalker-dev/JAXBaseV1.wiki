GOMONTH(dExpression | tExpression, nNumberOfMonths)


Status
Slated for Version 0.6

Remarks
Returns the date that is a specified number of months before or after a given Date or DateTime expression.

Parameters
dExpression
Starting Date expression.

tExpression
Starting DateTime expression.

nNumberOfMonths
Numeric expression, negative or positive, indicating how many months before or after the specified Date or DateTime.

Example
* Demonstrate GOMONTH()
CLEAR ALL
CLOSE ALL
SET EXCLUSIVE ON
SET CONSOLE ON
ACTIVATE CONSOLE
CLEAR

FOR I=-1 TO -10 STEP -1
? GOMONTH(DATE(),I)
ENDFOR

Return Value
Date

Note
GOMONTH() does not support dates earlier than 1752.

See Also
CMONTH() Function
DATETIME() Function
GETDATE() Function
GETDATETIME() Function
GETTIME() Function
