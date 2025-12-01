EVL(eExpression1, eExpression2)<br>


### Remarks
Returns a non-empty value of two expressions.<br><br>

### Parameters
**eExpression1**<br>
JAXBase expression to evaluate.<br>

**eExpression2**<br>
JAXBase expression to return if eExpression1 evaluates to an empty value.<br><br>

### Example
>`* Demonstrate EVL()`<br>
>`CLEAR ALL`<br>
>`CLOSE ALL`<br>
>`SET EXCLUSIVE ON`<br>
>`SET CONSOLE ON`<br>
>`ACTIVATE CONSOLE`<br>
>`CLEAR`<br>
>
>`? EVL("",1)	&& Returns 1`<br>
>`? EVL(1,7)	&& Returns 1`<br>


### Return Value
JAXBase data type or object<br><br>

### Note
eExpression2 does not have to be of the same data type as eExpression1.<br>

If eExpression1 evaluates to an empty value, then eExpression2 is returned.<br><br>

### See Also
[[EMPTY()]] Function<br>
