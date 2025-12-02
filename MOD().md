MOD(nDividend, nDivisor)


Status
Slated for Version 0.6

Remarks
Returns the modulus; the remainder of the nDividend divided by the nDivisor.

Parameters
nDividend
The numeric expression to divide.

nDivisor
The numeric expression of how many times to divide nDividend.

Example
* Demonstrate 
CLEAR ALL
CLOSE ALL
SET EXCLUSIVE ON
SET CONSOLE ON
ACTIVATE CONSOLE
CLEAR

? MOD(51,7)	&& Returns 2
? MOD(11,10)	&& Returns 1
? MOD(15.7/5)	&& Returns 0.7


Return Value
Numeric

Note
The MOD() function and % operator produce identical results.

See Also
% Operator
