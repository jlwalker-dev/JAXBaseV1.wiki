APARAMETERS ArrayName

### Remarks
APARAMETERS places all parameter values passed to the routine into a local array specified as aVar. If a variable exists with that name, it becomes unavailable as the new local variable takes precedence.  If no parameters were passed, then aVar will have one element holding a .null. value.<br>

The APARAMETERS statement must be the first executable command in a routine, otherwise an error will be generated.<br>

By default, parameters sent using DO / WITH commands are handle where Arrays and Objects are passed by reference and all others are sent by value.  However, the APARMETERS command will generate an error if you attempt to send an array as a parameter.<br><br>

### Abbreviations
APAR<br>
APARAMETER<br><br>

### Parameters
**ArrayName**<br>
Name of the array variable to place parameters passed from the calling program.<br><br>

### Example
>`* Demonstrate APARAMETERS`<br>
>`Do Testing1 WITH 1,3,9,”A”`<br>
>`RETURN`<br>
>
>`PROCEDURE Testing1`<br>
>`APARAMETERS aTest`<br>
>`LIST MEMO LIKE aTest`<br>
>`RETURN`<br><br>

### Note
If APAMETERS is used in the main program, then any parameters passed to it from outside the program, such as from a command prompt, are placed into the array by value.<br>

ByRef variables sent (such as arrray or objects sent in a DO/WITH statment) will be converted to ByValue<br><br>

### See Also
[[ALEN()]] Function<br>
[[DIMENSION]] Command<br>
[[DO FORM]] Command<br>
[[DO program]] Command<br>
[[LPARAMETERS]] Command<br>
[[PARAMETERS]] Command<br>
[[User Defined Functions]]
