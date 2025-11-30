AERROR(ArrayName)<br>


### Remarks
Puts one or more rows of error information from the error stack into the specified ArrayName and returns the number of rows in the array.<br><br>

### Parameters
**ArrayName**<br>
Name of the array to create with information from the error stack.<br><br>

### Example
>`* Test the AERROR() function`<br>
>`TRY`<br>
>`	DIMENSION aTest[3]`<br>
>`	aTest[4]=7`<br>
>`CATCH`<br>
>`	AERROR(aErrInfo)`<br>
>`	DISPLAY MEMORY LINE aErrInfo	&& Displays the captured error information`<br>
>`ENDTRY `<br>


### Returns
Numeric<br><br>

### Note
When a JAXBase error occurs, the array contains one row.<br>

Element | Description
-- | --
1 | Numeric.  The   error number returned, which is identical to ERROR().
2 | Character. The text of the error message, identical to   MESSAGE().
3 | Empty character string unless there is an error   parameter which is then returned.
4 | Returns the work area number.
5 | Returns the data session number.
6 | Character value of the program where the error   occurred.
7 | Numeric value of the line where the error occurred.

When an error occurs in an ODBC call, the array contains one or more rows for each ODBC error.<br>


Element | Description
-- | --
1 | Numeric.  The   error number returned, which is identical to ERROR().
2 | Character.  The   text of the error message, identical to MESSAGE().
3 | Character. The message related to the ODBC error.
4 | Character. The current ODBC SQL state.
5 | Numeric. The error number from the ODBC source.
6 | Character. The name of the SQL handle.
7 | Character. The name of the database.


The following table represents a function that is slated for Version 2<br>
When a communication error occurs, the array contains one or more rows for each error returned.<br>

Element | Description
-- | --
1 | Numeric.  The   error number returned, which is identical to ERROR().
2 | Character.  The   text of the error message, identical to MESSAGE().
3 | Character. The error text returned from the called   program.
4 | Character. The name of the program called.
5 | Character. The empty string or additional error   information from the called program.
6 | Character. The address of the called program (such as   IP address).
7 | Character. The empty string or other connection   information related to the address.

### See Also
[[ERROR]] Command<br>
[[ERROR()]] Function<br>
[[MESSAGE()]] Function<br>
[[ON ERROR]] Command<br>
[[OPEN DATABASE]] Command<br>
[[JAXBase Error Messages]]<br>
[[JAX Classes]]
