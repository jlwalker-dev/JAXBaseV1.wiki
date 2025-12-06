AINSTANCE(ArrayName, cClassName)<br>


### Remarks
Places instances of a class into a variable array and returns the number of elements created.<br><br>

### Parameters
**ArrayName**<br>
The name of the array to which the instances will be written.<br>

**cClassName**<br>
The name of the class to search.<br><br>

### Example
>`CLEAR`<br>
>`CLEAR ALL`<br>
>`goObj1=CREATEOBJECT('TEXTBOX')`<br>
>`goObj2=CREATEOBJECT('TEXTBOX')`<br>
>
>`? AINSTANCE(gaTest, 'textbox')	&& Returns 2`<br>
>`DISPLAY MEMORY LIKE gaTest		&& Displays the two references`<br>


### Returns
Numeric<br><br>

### Note
If the array name already exists and there are references returned, the array overwrites what's there and is given the corresponding number of elements.  If the array name does not exist, it creates it.<br>

Class elements assigned to arrays using CREATEOBJECT(), NEWOBJECT(), or linked to variables, such as in the DO FORM command, are recognized.<br>

If an object's class or baseclass properties match cClassName, it will be added to the array.<br><br>

### See Also
[[ADD CLASS]] Command<br>
[[AMEMBERS()]] Function<br>
[[CREATE CLASS]] Command<br>
[[CREATE CLASSLIB]] Command<br>
[[CREATEOBJECT()]] Function<br>
[[DEFINE CLASS]] Command<br>
[[DO FORM]] Command<br>
