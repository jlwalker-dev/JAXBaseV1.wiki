FUNCTION cName<br>

### Status
Slated for Version 1<br><br>

### Abbreviation
FUNC<br><br>

### Remarks
Marks the start of a user defined function.<br><br>

### Parameters
cName
Character literal name of the function it will be referenced as.<br><br>

### Example
>`* Demonstrate FUNCTION`<br>
>`CLEAR ALL`<br>
>`CLOSE ALL`<br>
>`SET CONSOLE ON`<br>
>`ACTIVATE CONSOLE`<br>
>`CLEAR`<br>
>
>`DO TEST1 WITH 9`<br>
>`RETURN`<br>
>
>`FUNCTION TEST1`<br>
>`PARAMETERS nVal`<br>
>`? nVal`<br>
>`RETURN`<br>


### Note
FUNCTION is included for compatibility with other dialects.  FUNCTION is equivalent to PROCEDURE in JAXBase.<br><br>

### See Also
[[PROCEDURE]] Command<br>
[[Methods and Events]]<br>
