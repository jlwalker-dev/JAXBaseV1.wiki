EVALUATE(cExpression)<br>


### Remarks
Evaluates a character expression.<br><br>

### Parameters
**cExpression**<br>
Character expression representing an eExpression.<br><br>

### Example
>`* Demonstrate EVALUATE()`<br>
>`CLEAR ALL`<br>
>`CLOSE ALL`<br>
>`SET CONSOLE ON`<br>
>`ACTIVATE CONSOLE`<br>
>`CLEAR`<br>
>
>`A="2+3"`<br>
>`? EVALUATE(A)	&& Returns 5`<br>
>
>`A="2>3"`<br>
>`? EVALUATE(A)	&& Returns .F.`<br>
>
>`B=7`<br>
>`A="B+2"`<br>
>`? EVALUATE(A)	&& Returns 9`<br>

### Return Value
JAXBase data type or object<br><br>

### Note
cExpression must represent a valid JAXBase expression or an error will be generated.<br>

Maximum cExpression length is 255 characters.<br>

EVALUATE() is usually faster than macro substitution, so use it whenever possible.<br><br>

### See Also
[[TYPE()]] Function<br>
[[VARTYPE()]] Function<br>
