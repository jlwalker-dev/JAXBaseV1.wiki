DODEFAULT([eParameter1 [, eParameter2] ...])<br>

### Remarks
Executes the parent class event or method of the same name from within a subclass.<br>

### Parameters
**eParameter1 [,eParameter2] …**<br>
Specifies parameters that are passed to the parent class event or method.<br><br>

### Example

	* Demonstrate DODEFAULT()
	CLEAR ALL
	CLOSE ALL
	SET EXCLUSIVE ON
	SET CONSOLE ON
	ACTIVATE CONSOLE
	CLEAR

	T=CREATECLASS("TEST1")
	? T.ReturnProperty("MYPROPERTY")	&& Displays 1
	RETURN

	DEFINE CLASS TEST0 AS COLLECTION
		MyProperty=1
	
		PROCEDURE ReturnProperty(cProp)
			RETURN EVALUATE("this."+cProp)
		ENDPROCEDURE
	ENDDEFINE

	DEFINE CLASS TEST1 AS TEST0
		MyProperty=2

		PROCEDURE ReturnProperty(cProp)
			RETURN DODEFAULT(cProp)
		ENDPROCEDURE
	ENDDEFINE


### Return Value
JAXBase supported data type or object<br><br>

### Notes
If there is no underlying user code or JAXBase action to be executed, the command is ignored.<br>

If no return value is specified, .T. is returned.<br>

**WARNING:** Unlike other languages, the underlying code is never executed if there is executable code in the method.  For instance, if you place code into the _REFRESH_ method of a form, unless you also include **DODEFAULT** or **DODEFAULT()**, the form will never refresh.<br><br>


### See Also
[[DODEFAULT]] Command<br>
[[NODEFAULT]] Command<br>
[[:: Scope operator]]<br>