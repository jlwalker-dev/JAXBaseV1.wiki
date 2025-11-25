CLEAR ERRORS<br>


### Remarks
Clears all errors from the error stack.<br>

### Note
When an error occurs in a class or user code inside the class, the error is logged to the AError array in the class and not the application error stack.  When an error occurs in code, that is sent to the error stack.  By default, the error stack will increase by one every time an error is encountered and will retain the 25 most recent errors.


