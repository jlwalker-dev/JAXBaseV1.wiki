AGETFORMSETS(cArray [,cName])<br><br>

### Remarks
Returns all FormSet objects registered in the system<br><br>

### Parameters
**cArray**<br>
Name of array that will hold the list of matching form set names in the following format, listed in alpha order by name

Column | Description
 -- | --
1 | Name of form set
2 | ClassID of form
3 | Count of forms attached to the FormSet

**cName**<br>
Name to use in a case-insensitive search of form names<br>

### Notes
The AGETFORMSETS() function returns a numeric indicating the number of forms returned in the array.<br>

If the cName parameter is omitted, then all form set references are returned.<br><br>

<br>

### See Also
[[AGETFORMS()]] Function<br>
[[FORM]] Class<br>
[[FORMSET]] Class<br>
[[SCREEN]] Class<br>
