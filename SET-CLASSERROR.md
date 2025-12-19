SET CLASSERROR ON | OFF<br>

### Remarks
Indicates if an error in a class should be handle by JAXBase or handled internally.<br><br>

### Parameters
**ON | OFF**
If ON (default), errors will report to the JAXBase system error handler like all other commands and functions.  If set to OFF, an error that occurs in a class will only report to its internal Error() method.

### Notes
When an error is detected in the execution of a class, the AError array property is updated with the new error, and the ERROR method is fired.  If there is no defined code in that method, or if DODEFAULT is executed, then the base method will throw the error as a JAX error if CLASSERROR is set ON.  Otherwise, processing continues without interruption.  The only exception is if an error is detected in the error method, in which case the unhandled error is reported to the JAXBase runtime.  The AError array property will contain the error(s) encountered before the error method was called.<br><br>

### See Also
[[TRY/CATCH/FINALLY/ENDTRY]] Command<br>
[[Errors List]]<br>

