ASC(cExpression)<br>


### Remarks
Returns the ASCII value of the first character of the character expression.<br>

### Parameters
**cExpression**<br>
A character expression.<br>

### Example
>`CLEAR ALL`<br>
>`CLOSE ALL`<br>
>`SET CONSOLE ON`<br>
>`ACTIVATE CONSOLE`<br>

>`lcStr="FOUR SCORE"`<br>
>
>`FOR I=1 TO LEN(lcStr)`<br>
>`	? ASC(SUBSTR(lcStr,I,1))`<br>
>`ENDFOR`<br>

### Note
ASC() will only return the ASCII value of the first character if given more than one.<br><br>

### See Also
[[CHR()]] Function<br>
[[SUBSTR()]] Function<br>
[[JAXBase Character Functions]]<br>

