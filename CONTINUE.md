CONTINUE<br>

### Remarks
Sends control to the bottom of the looping structure.<br>

### Abbreviation
CONT<br>

### Example
>`SET TALK OFF`<br>
>`CLOSE DATABASES`<br>
>`USE customers  && Open Customer table`<br>
>
>`STORE 0 TO gnCount`<br>
>
>`LOCATE FOR ALLTRIM(UPPER(customers.country)) = 'CANADA' `<br>
>
>`* All records are displayed where the country is equal to CANADA.`<br>
>`DO WHILE FOUND()`<br>
>`   gnCount = gnCount + 1`<br>
>`   ? company,address,city,country`<br>
>`   CONTINUE`<br>
>`ENDDO`<br>
>
>`? 'Total companies: '+ LTRIM(STR(gnCount))`<br>


### Notes
After a successful LOCATE, the CONTINUE command looks for the next match based on the same criteria as the LOCATE and set the FOUND(), EOF(), and RECNO() accordingly.<br>

A CONTINUE that is issued after a failed LOCATE/CONTINUE set the record pointer past the end of the file and set FOUND() to .F. (false), EOF() to .T. (true), and RECNO() to record count + 1.<br>

CONTINUE can be repeated endlessly without generating an error, using FOUND() will allow you to detect if it was successful.<br>

### See Also
[[EOF()]] Function<br>
[[FOUND()]] Function<br>
[[LOCATE]] Command<br>
[[SEEK]] Command<br>
