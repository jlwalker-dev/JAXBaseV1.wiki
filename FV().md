FV(nPayment, nInterestRate, nPeriods)


Status
Slated for Version 0.6

Remarks
Returns the present value amount of each payment (positive or negative).

Parameters
nPayment
Numeric expression specifying the periodic payment amount.

nInterestRate
Numeric expression specifying the interest rate per period.  If calculating monthly payments with annual interest, divide the interest rate by 12.

nPeriods
Numeric expression specifying the total number of payments to be made.

Example
* Demonstrate 
CLEAR ALL
CLOSE ALL
SET CONSOLE ON
ACTIVATE CONSOLE
CLEAR

? FV(500, .075/12, 48)	&& Displays 27887.93


Return Value
Numeric

Note
FV() assumes on-time payments earning compound interest providing the ability to create an investment plan.

See Also
CALCUALTE Command
FV() Function
PV() Function
