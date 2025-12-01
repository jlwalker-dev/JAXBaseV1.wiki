EMPTY(eExpression)<br>


### Remarks
Returns a logical value if eExpression evaluates to an empty value.<br><br>

### Parameters
**eExpression**<br>
Expression to test.<br><br>

### Example
>`* Demonstrate EMPTY()`<br>
>`CLEAR ALL`<br>
>`CLOSE ALL`<br>
>`SET CONSOLE ON`<br>
>`ACTIVATE CONSOLE`<br>
>`CLEAR`<br>
>
>`? 0,EMPTY(0)`<br>
>`? 1,EMPTY(1)`<br>
>`? "",EMPTY("")`<br>
>`? "HI",EMPTY("HI")`<br>
>`? .F.,EMPTY(.F.)`<br>
>`? .T.,EMPTY(.T.)`<br>

### Return Value
Logical<br><br>

### Note
All JAXBase data types have an empty value and EMPTY() will return true (.T.) if the expression evaluates to an empty value, as described in the following table.<br>

Expression Type | Evaluates to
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

### See Also
[[LEN()]] Function<br>
[[TYPE()]] Function<br>
[[ISNULL()]] Function<br>
