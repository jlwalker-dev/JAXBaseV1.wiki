RETURN [eExpression]<br>


### Remarks
Returns a value to the calling statement.<br><br>

### Parameters
**eExpression**>`
Expression to return to the calling statement.<br><br>

### Example
>`* Demonstrate RETURN`<br>
>`CLEAR ALL`<br>
>`CLOSE ALL`<br>
>`SET CONSOLE ON`<br>
>`ACTIVATE CONSOLE`<br>
>`CLEAR`<br>
>
>`? TEST1(1,2)`<br>
>`RETURN`<br>
>
>`PROCEDURE TEST1`<br>
>`PARAMETERS A,B`<br>
>`RETURN A+B`<br>


### Note
If there is no eExpression to return, the true (.T.) value is returned by default.

When the application is exiting to the operating system, the following occurs:<br>
  * If the value is boolean True (.T.), it will be translated to the numeric value zero (0).  <br>
  * If the application attempts to return anything but .T. or a numeric value, an error is raised.<br>
  * Decimal values are converted to Integer.<br><br>

### See Also
[[DO Program]] Command<br>
[[DO Form]] Command<br>
[[User Defined Functions]]<br>

