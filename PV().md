PV(nPayment, nInterestRate, nPayments)


Status
Slated for Version 0.6

Remarks
Returns the present value amount of each payment (positive or negative).

Parameters
nPayment
Numeric expression specifying the periodic payment amount.

nInterestRate
Numeric expression specifying the interest rate per period.  If calculating monthly payments with annual interest, divide the interest rate by 12.

nPayments
Numeric expression specifying the total number of payments to be made.

Example
* Demonstrate 
CLEAR ALL
CLOSE ALL
SET CONSOLE ON
ACTIVATE CONSOLE
CLEAR

? PV(500, .075/12, 48)	&& Displays 20679.19


Return Value
Numeric

Note
PV() assumes on-time payments and fixed interest providing the ability to create a investment plan.

See Also
CALCUALTE Command
FV() Function
PAYMENTS() Function
