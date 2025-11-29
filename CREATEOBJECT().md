
Remarks
Creates an object from a built in or user defined class definition.

Parameters
cClassName
Name of the built in JAXBase class or a user defined class.

eParametersArray
A two-dimensional array with the first column holding the property name and the second column holding the value to place into the property.  

Example
* Demonstrate 
CLEAR ALL
CLOSE ALL
SET EXCLUSIVE ON
SET CONSOLE ON
ACTIVATE CONSOLE
CLEAR

aForm=CREATEOBJECT("FORM")
? aForm.Name		&& Displays FORM1


Return Value
Class Object

Note
Properties names in the array that do not exist will attempt to be added to the class.  If a property cannot be added or updated, an error will be generated.

The value of empty string will default to the empty value of that property.

See Also
DEFINE CLASS Command
GETOBJECT( ) Function
NEWOBJECT( ) Function
RELEASE Command
SET CLASSLIB Command
