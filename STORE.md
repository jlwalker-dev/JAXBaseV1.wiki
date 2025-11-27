STORE eExpression1 [,eExpression2...] TO cVar1 [, cVar2...]<br>


### Remarks
Assigns a value to a variable or property, or a list of values to a list of properties.<br><br>

### Parameters
**eExpression1 [, eExpression2…]**<br>
One or more expressions that evaluate to JAXBase data types, objects, or .NULL.<br>

**TO cVar1 [, cVar2…]**<br>
One or more character literal names of variables to which the expressions are assigned.<br><br>

### Example
>`* Demonstrate STORE`<br>
>`CLEAR ALL`<br>
>`CLOSE ALL`<br>
>`SET CONSOLE ON`<br>
>`ACTIVATE CONSOLE`<br>
>`CLEAR`<br>
>
>`STORE 0,1,2 TO A,B,C`<br>
>`? A,B,C`<br><br>


### Note
There must be the same number of expressions as variable names, or an error will be generated.<br>

If you assign a value to an array instead of an array element, then that value is assigned to all elements of the array.<br><br>

### See Also
[[Arrays, Variables, and Objects]]<br>
