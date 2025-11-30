AMEMORY(ArrayName,cTypes,lReturnRef)<br>


### Remarks
Returns an array of memory objects found in the application.<br><br>

### Parameters
**cTypes**<br>
A character expression defining what memory types to return.  You may specify more than one by supplying a comma-delimited list.  <br>

Type | Description
-- | --
ALL | Returns Arrays, Forms, Menus, Objects, and Variables
ARRAYS | Returns a list of all arrays in memory
FORMS | Returns a list of all instantiated forms
MENUS | Returns a list of all instantiated menus
OBJECTS | Returns a list of all objects
VARIABLES | Returns a list of all variables that are not arrays or   objects

**lReturnRef**
If True (.T.), objects, menus, and forms will be returned, by reference, into column 8 of the array.<br>


### Example



 
### Note
AMEMORY returns an array in the following format.

Column | Description
-- | --
1 | Name of object or variable
2 | VARTYPE of memory object (C, D, N, L, O, T, X)
3 | Scope,Level of object or variable (A local variable in   level 3 returns L,3)
4 | Procedure or method
5 | Program or class
6 | Rows (0 if not an array)
7 | Columns (0 if not an array)
8 | Object reference

Object references are read-only.<br>

Items with a scope of L cannot be accessed directly.  The highest level of a private object or memory variable takes precedence over other variables or objects of the same name at a lower level.<br>


### See Also
[[DISP MEMORY]] Command<br>
[[AVARIABLE()]] Function<br>
