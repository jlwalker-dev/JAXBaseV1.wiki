FV(nPayment, nInterestRate, nPeriods)<br>


### Remarks
Returns the present value amount of each payment (positive or negative).<br><br>

### Parameters
**nPayment**<br>
Numeric expression specifying the periodic payment amount.<br>

**nInterestRate**<br>
Numeric expression specifying the interest rate per period.  If calculating monthly payments with annual interest, divide the interest rate by 12.<br>

**nPeriods**<br>
Numeric expression specifying the total number of payments to be made.<br><br>

### Example

	* Demonstrate  FV()
	CLEAR ALL
	CLOSE ALL
	SET CONSOLE ON
	ACTIVATE CONSOLE
	CLEAR
	
	? FV(500, .075/12, 48)	&& Displays 27887.93


### Return Value
Numeric<br>

### Note
FV() assumes on-time payments earning compound interest providing the ability to create an investment plan.<br><br>

### See Also
[[CALCULATE]] Command<br>
[[FV()]] Function<br>
[[PV()]] Function<br>

Functions [[F through L]]<br>
