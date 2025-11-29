DODEFAULT([eParameter1 [, eParameter2] ...])


Status
Slated for Version 1.0

Remarks
Executes the parent class event or method of the same name from withing a subclass.

Parameters
eParameter1 [,eParameter2] …
Specifies parameters that are passed to the parent class event or method.

Example
* Demonstrate 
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

Return Value
JAXBase supported data type or object
