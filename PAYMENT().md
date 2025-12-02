PAYMENT(nPrincipal, nInterestRate, nPayments)<br>


### Remarks
Returns the amount of each payment on a fixed-interest loan.<br><br>

### Parameters
**nPricipal**<br>
Numeric expression specifying the original loan amount.<br>

**nInterestRate**<br>
Numeric expression specifying the interest rate per period.  If calculating monthly payments with annual interest, divide the interest rate by 12.<br>

nPayments
Numeric expression specifying the total number of payments to be made.<br><br>

### Example

	* Demonstrate  PAYMENT()
	CLEAR ALL
	CLOSE ALL
	SET CONSOLE ON
	ACTIVATE CONSOLE
	CLEAR
	
	? PAYMENT(100000, .105/12, 240)	&& Displays 998.38


### Return Value
Numeric<br><br>

### Note
PAYMENT() assumes on-time payments and fixed interest, providing the ability to create a payment plan.<br><br>

### See Also
[[CALCUALTE]] Command<br>
[[FV()]] Function<br>
[[PV()]] Function<br>
