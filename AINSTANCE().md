AINSTANCE(ArrayName, cClassName)


Status
Slated for Version 0.6

Remarks
Places instances of a class into a variable array and returns the number of elements created.

Parameters
ArrayName
The name of the array to which the instances will be written.

cClassName
The name of the class to search.

Example
CLEAR ALL
goObj1=CREATEOBJECT('TEXTBOX')
goObj2=CREATEOBJECT('TEXTBOX')

? AINSTANCE(gaTest, 'textbox')	&& Returns 2
DISPLAY MEMORY LIKE gaTest		&& Displays the two references


Returns
Numeric

Note
If the array name already exists and there are references returned, the array overwrites what's there and is given the corresponding number of elements.  If the array name does not exist, it creates it.

Class elements assigned to arrays using CREATEOBJECT(), NEWOBJECT(), or linked to variables, such as in the DO FORM command are recognized.


See Also
ADD CLASS Command
AMEMBERS( ) Function
CREATE CLASS Command
CREATE CLASSLIB Command
CREATEOBJECT( ) Function
DEFINE CLASS Command
DO FORM
