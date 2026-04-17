Object::Method


### Status
Slated for Version 1.0<br>

### Remarks
The scope operator allows you to call a specific method in a specific class. <br>

### Example
Please look at the SCOPETEST.PRG in the EXAMPLES folder for more information on how to use the scope operator.<br>

### Notes
The object can be a JAXBase base class that supports methods.  The EMPTY class, for example, does not allow methods, so attempting to scope a class based on the EMPTY class will raise an error.<br>

The scoped object can be any object that has been loaded into the application, whether it is a user defined class, base class, parent of an active class, or simply referred to using the SET CLASSLIB TO command.<br>

### See Also
Functions [[A through E]]<br>
Functions [[F through L]]<br>
Functions [[M through Y]]<br>
