ERROR()<br>


### Remarks
Returns the last program error captured by JAXBase.  An ON ERROR, TRY…CATCH, or Error method must be active to be able to use the ERROR() function.<br>

### Example
>`* Demonstrate ERROR()`<br>
>`CLEAR ALL`<br>
>`CLOSE ALL`<br>
>`SET CONSOLE ON`<br>
>`ACTIVATE CONSOLE`<br>
>`CLEAR`<br>
>
>`TRY`<br>
>`	ERROR 10`<br>
>`CATCH`<br>
>`	? ERROR()`<br>
>`ENDTRY`<br>


### Return Value
Numeric<br>

### Note
ERROR() returns the error number and MESSAGE() returns the error text related to the error.<br>

ERROR() is reset by RETURN or RETRY.<br><br>

### See Also
[[ON ERROR]] Command<br>
[[TRY/CATCH]] Command<br>
[[ERROR Method]]<br>
