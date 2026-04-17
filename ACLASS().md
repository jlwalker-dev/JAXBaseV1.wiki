ACLASS(ArrayName, ClassObject)<br>


### Remarks
Returns an array containing the hierarchy of the class names. <br><br>

### Parameters
**ArrayName**<br>
The name of the array to place the results.  If the array name does not exist, it is created.  If the name exists, it is overwritten to the correct size.  The array will be returned as a one-dimensional array.<br>

**ClassObject**<br>
The Object you wish to interrogate.<br><br>

### Example
>`* Create two custom classes and get the`<br>
>`* names of the class hierarchy `<br>
>`CLEAR`<br>
>`lnCount=ACLASS(laNames,"MyTextBox")`<br>
>`DISPLAY MEMORY LIKE mytextbox`<br>
>
>`DEFINE CLASS MYTXBOX AS TEXTBOX`<br>
>`ENDDEFINE`<br>
>
>`DEFINE CLASS MYTEXTBOX AS MYTXBOX`<br>
>`ENDDEFINE`<br>


### Return Value
Numeric<br><br>

### Note
Returns 0 if the array cannot be created, otherwise the number of elements in the array.<br>

### See Also
[[ADD CLASS]] Command<br>
[[AMEMBERS()]] Function<br>
[[CREATE CLASS]] Command<br>
[[DEFINE CLASS]] Command<br>
Functions [[A through E]]<br>
Functions [[F through L]]<br>
Functions [[M through Y]]<br>
