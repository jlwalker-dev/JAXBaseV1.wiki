AGETFORMS(cArray [,cName])<br><br>

### Remarks
The _Screen.Forms array holds a list of all forms created in the JAXBase environment<br><br>

### Parameters
**cArray**<br>
Name of array that will hold the list of matching form names in the following format, listed in alpha order by name

Column | Description
 -- | --
1 | Name of form
2 | ClassID of form
3 | _Screen.Forms index of form
4 | _Screen.FormSet index if parent is a formset

**cName**<br>
Name to use in a case-insensitive search of form names<br>

### Notes
The AGETFORMS() function returns a numeric indicating the number of forms returned in the array.<br>

If the cName parameter is omitted, then all form references are returned.<br><br>

<br>

### See Also
[[AGETFORMSETS()]] Function<br>
[[FORM]] Class<br>
[[FORMSET]] Class<br>
[[_Screen]] Class<br>
