ISBLANK(eExpression)<br>


### Remarks
Determines if an expression is blank or empty.<br><br>

### Parameters
**eExpression**<br>
JAXBase data type expression.<br><br>

### Example

	* Demonstrate  ISBLANK()
	CLEAR ALL
	CLOSE ALL
	SET CONSOLE ON
	ACTIVATE CONSOLE
	CLEAR
	
	? ISBLANK(0)
	? ISBLANK("")
	? ISBLANK(CHR(0))
	? ISBLANK({//})


### Return Value
Logical<br><br>

### Note
ISBLANK() returns a logical true (.T.) value based on the following.<br>

Expression   Type | Evaluates   to
-- | --
Binary or General field   Varbinary data | 0x0 or zero bytes
Character or Memo | Empty string or all spaces
Currency | 0
Date | Value equivalent to CTOD('')
DateTime | Value equivalent to CTOT('')
Double | 0
Float | 0
Integer | 0
Logical | .F.
Numeric | 0

<br>

### See Also
[[APPEND]] Command<br>
[[BLANK]] Command<br>
[[EMPTY()]] Function<br>
[[ISNULL()]] Function<br>
[[LEN()]] Function<br>

