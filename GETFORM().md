GETFORM(cClassID)

### Remarks
Returns a form object reference based on the form ClassID property<br><br>

### Parameters
**cClassID**
12 character class ID assigned to the desired form<br><br>

### Notes
Every form created in the current JAXBase environment is registered to the _Screen.Forms array.  The GETFORM() function provides a built-in way to quickly find a form by classID.<br>

Use the [[AGETFORMS()]] function to get a list of all forms using the form's name.<br><br>


### See Also
[[AGETFORMS()]] Function<br>
[[_Screen]] object<br>
Functions [[F through L]]<br>
