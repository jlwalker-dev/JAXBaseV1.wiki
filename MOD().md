MOD(nDividend, nDivisor)<br>

### Remarks
Returns the modulus; the remainder of the nDividend divided by the nDivisor.<br><br>

### Parameters
**nDividend**<br>
The numeric expression to divide.<br>

**nDivisor**<br>
The numeric expression of how many times to divide nDividend.<br>

### Example

	* Demonstrate MOD()
	CLEAR ALL
	CLOSE ALL
	SET CONSOLE ON
	ACTIVATE CONSOLE
	CLEAR
	
	? MOD(51,7)	&& Returns 2
	? MOD(11,10)	&& Returns 1
	? MOD(15.7/5)	&& Returns 0.7


### Return Value
Numeric<br><br>

### Note
The MOD() function and % operator produce identical results.<br><br>

### See Also
[[%]] Operator<br>
