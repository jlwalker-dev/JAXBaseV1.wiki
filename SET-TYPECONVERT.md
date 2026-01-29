SET TYPECONVERT ON|OFF<br>

### Remarks
SET TYPECONVERT is used in conjunction with strongly typed variables.<br><br>

### Properties
**ON|OFF**<br>
If the wrong value type is passed into a strongly typed variable when off, such as assigning a number to a character variable, an error is raised.<br>

If ON, then a conversion will be attempted if the wrong value type is passed to a strongly typed variable.  The following table shows valid conversions.<br><br>

Variable Type | Allowed Conversions
 -- | --
C | Straight string conversion<br> Example: logical becomes ".T." or ".F."
L | Empty string becomes .F. while a non-empty string becomes .T.<br> Numeric value 0 becomes .F., all other numeric values are true.
D | Strings will force an attempt to convert to a Date value
T | Strings will force an attempt to convert to a Date value
N | Date will convert to a number in the format YYYYNNDD<br>DateTime will convert to a number in the format YYYYNNDDHHMMSS (using 24-hour format for time)<br>Strings will convert to if a valid numberic value<br>Logical will convert to 1 for .T. and 0 for .F.

<br>

### Example


### Notes



### See Also
[[LOCAL]] Command<br>
[[LPARAMETERS]] Command<br>
[[PARAMETERS]] Command<br>
[[PRIVATE]] Command<br>
[[PUBLIC]] Command<br>
[[SET M through T]]<br>