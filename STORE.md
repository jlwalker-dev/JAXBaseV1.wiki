STORE eExpression1 [,eExpression2...] TO cVar1 [, cVar2...]<br>


### Remarks
Assigns a value to a variable or property, or a list of values to a list of properties.<br><br>

### Parameters
**eExpression1 [, eExpression2…]**<br>
One or more expressions that evaluate to JAXBase data types, objects, or .NULL.<br>

**TO cVar1 [, cVar2…]**<br>
One or more character literal names of variables to which the expressions are assigned.<br><br>

### Example

	* Demonstrate STORE
	CLEAR ALL
	CLOSE ALL
	SET CONSOLE ON
	ACTIVATE CONSOLE
	CLEAR
	
	STORE 0,1,2 TO A,B,C
	? A,B,C


### Note
There must be the same number of expressions as variable names, or an error will be generated.<br>

If you assign a value to an array instead of an array element, then that value is assigned to all elements of the array.<br>

If you assign an object to a variable, and then assign that variable to another variable, changes you make to the second variable are reflected in the first. The following example will demonstrate this.<br>

	a=CREATEOBJECT("FORM")
	a.Caption="HELLO"
	btst=a
	btst.Caption="Good Bye!"
	? btst.Caption, atst.Caption

It is important to remember that A through J are shortcuts to the first 10 workareas.  In the above example, if there is an open table in the first workarea (A) and there is a field called caption, an error would be raised for trying to assign a value to a field rather than using REPLACE.  However, if there is no field named Caption, then the object in variable A would be referenced. Best practice is to not use the variables A through J to store an object reference.<br><br>

<br>

### See Also
[[Arrays, Variables, and Objects]]<br>
