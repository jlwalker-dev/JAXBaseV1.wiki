ACLASS(ArrayName, ClassObject)


Status
Slated for Version 1.0

Remarks
Returns an array containing the hierarchy of the class names. 

Parameters
ArrayName
The name of the array to place the results.  If the array name does not exist, it is created.  If the name exists, it is overwritten to the correct size.  The array will be returned as a one-dimensional array.

ClassObject
The Object you wish to interrogate.

Example
* Create two custom classes and get the
* names of the class hierarchy 
CLEAR
lnCount=ACLASS(laNames,"MyTextBox")
DISPLAY MEMORY LIKE mytextbox

DEFINE CLASS MYTXBOX AS TEXTBOX
ENDDEFINE

DEFINE CLASS MYTEXTBOX AS MYTXBOX
ENDDEFINE


Return Value
Numeric

Note
Returns 0 if the array cannot be created, otherwise the number of elements in the array.

See Also
ADD CLASS Command
AMEMBERS() Function
CREATE CLASS Command
CREATE OBJECT Command
DEFINE CLASS Command
