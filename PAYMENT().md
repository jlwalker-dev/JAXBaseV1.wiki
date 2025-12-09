PAYMENT(nPrincipal, nInterestRate, nPayments)<br>


### Remarks
Returns the amount of each payment on a fixed-interest loan.<br><br>

### Parameters
**nPricipal**<br>
Numeric expression specifying the original loan amount.<br>

**nInterestRate**<br>
Interest rate per period.  If monthly, divide by 12.

nPayments
Numeric expression specifying the total number of monthly payments to be made.<br><br>

### Example

	* Demonstrate  PAYMENT()
	CLEAR ALL
	CLOSE ALL
	SET CONSOLE ON
	ACTIVATE CONSOLE
	CLEAR
	
	? PAYMENT(100000, 10.5/12, 240)	&& Displays 998.38


### Return Value
Numeric<br><br>

### Note
PAYMENT() assumes on-time payments and fixed interest, providing the ability to create a payment plan.<br>

Warning: The interest calculated is based on payment periods and does not take into account number of days per period.  Some industries track the number of days per period and adjust the interest accordingly, either because of regulation, laws, or as a common practice.<br><br>

### See Also
[[CALCULATE]] Command<br>
[[FV()]] Function<br>
[[PV()]] Function<br>
