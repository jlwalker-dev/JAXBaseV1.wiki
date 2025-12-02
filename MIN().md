MIN(eExpression1, eExpression2, eExpression3 ...)

Remarks
MAX returns the maximum value from a list of values of the same type.  
Parameters
eExpression1, eExpression2, eExpression3 …
List of same data type values to compare.

Example

	* Demonstrate MAX()
	CLEAR ALL
	CLOSE ALL
	SET EXCLUSIVE ON
	SET CONSOLE ON
	ACTIVATE CONSOLE
	CLEAR
	
	? MIN(1,2,3) 			&& Returns 1
	? MIN(-4,1,1.5,0.24,2) 	^& Returns -4
	? MIN("A","D4","p","Z")	&& Returns "A"

Return Value
Value of same data type as those compared

See Also
CALCULATE Command
MAX() Function
