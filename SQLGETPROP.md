SQLGETPROP(nHandle, cProperty)<br>

<br>

### Remarks
Gets the properties of the associated SQL class used by the SQL Functions

<br>

### Parameters
**nHandle**<br>
Specifies the handle to commit transactions.<br>

**cProperty**<br>
Name of the SQL class property to retrieve.<br>

<br>

### Returns
Object, Array, Character, Numeric, or Logical data type.<br>

<br>

### Notes
The [[SQL Functions]] use the [[SQL]] class, and you can typically use less code and memory if you use the SQL class instead of the SQL Functions.<br>

If you attempt to update a protected property (BaseClass, Parent, etc), a JAXBase error is raised.<br>

Please see the [[SQL]] class for a list of properties supported.<br>

<br>

### See Also
[[CREATE CONNECTION]]<br>
[[SQLEXEC]]<br>
[[SQLROLLBACK]]<br>
[[SQLSETPROP]]<br>
[[SQLSTRINGCONNECT]]<br><br>[[SQL Functions]]<br>
