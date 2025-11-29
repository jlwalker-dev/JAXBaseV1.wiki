EMPTY(eExpression)


Remarks
Returns a logical value if eExpression evaluates to an empty value.

Parameters
eExpression
Expression to test.

Example
* Demonstrate 
CLEAR ALL
CLOSE ALL
SET EXCLUSIVE ON
SET CONSOLE ON
ACTIVATE CONSOLE
CLEAR

? 0,EMPTY(0)
? 1,EMPTY(1)
? "",EMPTY("")
? "HI",EMPTY("HI")
? .F.,EMPTY(.F.)
? .T.,EMPTY(.T.)

Return Value
Logical

Note
All JAXBase data types have an empty value and EMPTY() will return true (.T.) if the expression evaluates to an empty value, as described in the following table.

Expression   Type | Evaluates   to
-- | --
Binary or General field   Varbinary data | 0x0 or zero bytes
Character or Memo | Empty string
Currency | 0
Date | Value equivalent to CTOD('')
DateTime | Value equivalent to CTOT('')
Double | 0
Float | 0
General | 0x0 or zero bytes
Integer | 0
Logical | .F.
Numeric | 0

See Also
LEN() Function
TYPE() Function
ISNULL() Function
