SET CLASSERROR ON | OFF<br>

### Remarks
Indicates if an error in a class should be thrown or handled internally.<br><br>

### Parameters
**ON | OFF**
If ON (default), errors will report to the JAXBase system error handler like all other commands and functions.  If set to OFF, an error that occurs in a class will only report to its internal Error() method.

### Notes
When an error is detected in the execution of a class, the AError array property is updated with the new error, and the ERROR method is fired.  If there is no defined code in that method, or if DODEFAULT is executed, then the base method will throw the error as a JAX error if CLASSERROR is set ON.  Otherwise, processing continues.  The only exception is if an error is detected while processing the error code, in which case the unhandled error is reported to the JAXBase runtime.<br><br>

### See Also
[[TRY/CATCH/FINALLY/ENDTRY]] Command<br>


