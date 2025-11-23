ADD OBJECT ClassName AS Class [WITH cPropertyList] [PROTECTED] [HIDDEN]


### Status
Slated for Version 0.6<br>

### Remarks
Specifies the name of the class to add in a definition.<br>

### Parameters
**ClassName**<br>
Character literal of name of the class to add to the definition.<br>

**AS Class**<br>
Indicate the class that ClassName is to be created using a specified class type<br>

**WITH cPropertylist**<br>
Comma-delimited list of properties to add or set in the class.<br>

**PROTECTED**
Sets the new class as protected and can't be updated from outside the definition.<br>

**HIDDEN**
Sets the new class so that it can only be seen from inside the definition.<br>

### Example
See DefineForm.prg in the EXAMPLES folder<br>

### Note
ADD OBJECT can only be used in a class definition.<br>

### See Also
[[DEFINE]] Command
