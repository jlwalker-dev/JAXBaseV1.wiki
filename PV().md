PV(nPayment, nInterestRate, nPayments)<br>


### Remarks
Returns the present value amount of each payment (positive or negative).<br><br>

### Parameters
**nPayment**<br>
Numeric expression specifying the periodic payment amount.<br>

**nInterestRate**<br>
Numeric expression specifying the interest rate per period.  If calculating monthly payments with annual interest, divide the interest rate by 12.<br>

**nPayments**<br>
Numeric expression specifying the total number of payments to be made.<br>

### Example

	* Demonstrate PF()
	CLEAR ALL
	CLOSE ALL
	SET CONSOLE ON
	ACTIVATE CONSOLE
	CLEAR
	
	? PV(500, .075/12, 48)	&& Displays 20679.19


### Return Value
Numeric<br><br>

### Note
PV() assumes on-time payments and fixed interest providing the ability to create a investment plan.<br><br>

### See Also
[[CALCUALTE]] Command<br>
[[FV()]] Function<br>
[[PAYMENTS()]] Function<br>
