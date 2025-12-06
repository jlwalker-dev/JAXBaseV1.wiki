APROCINFO(cArray, cFileName)

### Remarks
Places the names of procedures, class definitions, and class methods/events into an array<br><br>

### Parameters
**ArrayName**<br>
Name of the array that will hold the names of the member properties, procedures, or objects.<br>

**cFileName**<br>
Expression that specifies the source or compiled file you are interested in.<br><br>

### Returns
Numeric<br><br>

### Note
If the array name does not exist, it will be created.  If the array name already exists, it will be overwritten and the corresponding number of rows created, or 0 if none were created.  If no rows are created, the array will not be created, and if the array name already exists, it will not be changed.<br>

The array returns with the following information
Column | Description
-- | --
1 | Definition: CODE, CLASS
2 | Code block type: PROGRAM, PROCEDURE, base class name
3 | Name of class or code block
4 | Location of code block in compiled file

<br>

### See Also
[[ADD CLASS]] Command<br>
[[CREATE CLASS]] Command<br>
[[CREATE CLASSLIB]] Command<br>
[[DEFINE CLASS]] Command<br>
[[MODIFY COMMAND]] Command<br>
[[MODIFY CLASSLIB]] Command<br>
