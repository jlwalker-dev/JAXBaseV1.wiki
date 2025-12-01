ISBLANK(eExpression)


Remarks
Determines if an expression is blank or empty.

Parameters
eExpression
JAXBase data type expression.

Example
* Demonstrate 
CLEAR ALL
CLOSE ALL
SET EXCLUSIVE ON
SET CONSOLE ON
ACTIVATE CONSOLE
CLEAR

? ISBLANK(0)
? ISBLANK("")
? ISBLANK(CHR(0))
? ISBLANK({//})


Return Value
Logical

Note
ISBLANK() returns a logical true (.T.) value based on the following.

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

See Also
APPEND Command
BLANK Command
EMPTY() Function
ISNULL() Function
LEN() Function

