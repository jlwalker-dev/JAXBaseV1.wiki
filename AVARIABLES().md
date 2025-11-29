AVARIABLE(ArrayName, cSkeleton, tAllScopes)

WARNING
AVARIABLE() is under development, and this page may undergo changes before Version 1.0 is released.  Full support is slated for Version 2.

Remarks
Returns an array listing memory objects in a fashion like the DISPLAY MEMORY Command


Parameters
ArrayName

cSkeleton

tAllScopes
If True (.T.), retrieves variables from all levels and all scopes.  If False (.F.), (default) then returns only variables that are in scope.
 

Note
AVARIABLE() returns by value, so if a large amount of data is selected, then a large amount of memory is used.  It is better to limit the number of variables returned.


The array returned by AVARIA

Column | Description
-- | --
1 | Variable name
2 | Variable Type
3 | Private, Local, Public
4 | Row (0 if not an array)
5 | Column (0 if not an array)
6 | Value
7 | Program
8 | Level - 0 if tAllScopes is False (.F.)BLE() is as follows.

