ASESSIONS(ArrayName)<br>


### Remarks
Returns an array of active data sessions IDs.<br><br>

### Parameters
**ArrayName**<br>
Name of the array into which ASESSIONS() will place the session IDs.  Returns the number of elements created, which will always be at least 1 since Data Session 1 cannot be closed.<br>

### Example
* Demonstrate ASCAN()`<br>
>`CLEAR ALL`<br>
>`CLOSE ALL`<br>
>`SET CONSOLE ON`<br>
>`ACTIVATE CONSOLE`<br>
>
>`SELECT DATASESSION 2`<br>
>`SELECT DATASESSION 3`<br>
>
>`ASESSIONS(laDataSessions)`<br>
>`DISP MEMO LIKE laDataSessions`<br>
>
>`? `<br>
>`CLOSE DATASESSION 3`<br>
>
>`ASESSIONS(laDataSessions)`<br>
>`DISP MEMO LIKE laDataSessions`<br>


### Return Value
Numeric<br><br>

### Note
If the array name does not exist, it will be created.  If the array name already exists, it will be overwritten and the corresponding number of rows created, or 0 if none were created.  If no rows are created, the array will not be created, and if the array name already exists, it will not be changed.<br>

### See Also
[[SELECT DATASESSION]] Command<br>
[[CLOSE DATASESSION]] Command<br>
[[JAXBase Data Sessions]]<br>
