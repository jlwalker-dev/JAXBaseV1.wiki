GETFORM(cClassID)

### Remarks
Returns a form object reference based on the form ClassID property.

### Parameters
**cClassID**
12 character class ID assigned to the desired form

### Notes
Every form created in the current JAXBase environment is registered and can be searched by name (AGETFORMS) or by class ID (GETFORM). If the class ID cannot be found in the registered form list, a .NULL. is returned.


### See Also
[[AGETFORMS()]] Function<br>
[[AGETFORMSETS()]] Function<br>
Functions [[F through L]]<br>
