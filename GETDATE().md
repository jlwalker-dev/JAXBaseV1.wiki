GETDATE([lDateOnly, [dExpression | tExpression]])


Status
Slated for Version 0.6

Remarks
Opens the Date/Time dialog and return a Dates or DateTime value based lDateOnly setting.

Parameters
lDateOnly
Logical expression, if true (.T.) limits entry to a Date value, otherwise accepts Date and Time entry.

dExpression
Date expression for the starting date.

tExpression
DateTime expression for the starting date and time.

Example
* Demonstrate GETDATE()
CLEAR ALL
CLOSE ALL
SET EXCLUSIVE ON
SET CONSOLE ON
ACTIVATE CONSOLE
CLEAR

? GETDATE()


Return Value
Date value if lDateOnly is true (.T.) and DateTime value if lDateTime is false (.F.) or omitted.

 
Note
If lDateOnly is true (.T.), the time controls are greyed out.  Default is false (.F.) allowing the user to also set a time component.

If dExpression is provided and lDateOnly is false (.F.), the time component defaults to midnight.

If no Date or DateTime expression is provided, the current OS time is assumed.  The time component is affected by SET HOURS command.

See Also
DATE() Function
DATETIME() Function
GETTIME() Function
