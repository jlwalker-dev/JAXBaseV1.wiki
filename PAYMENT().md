PAYMENT(nPrincipal, nInterestRate, nPayments)


Status
Slated for Version 0.6

Remarks
Returns the amount of each payment on a fixed-interest loan.

Parameters
nPricipal
Numeric expression specifying the original loan amount.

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

? PAYMENT(100000, .105/12, 240)	&& Displays 998.38


Return Value
Numeric

Note
PAYMENT() assumes on-time payments and fixed interest providing the ability to create a payment plan.

See Also
CALCUALTE Command
FV() Function
PV() Function
