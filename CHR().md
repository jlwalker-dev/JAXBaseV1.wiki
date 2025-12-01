CHD(nExpression)<br>


### Remarks
Returns the character associated with the numeric expression.<br><br>

### Parameters
**nExpression**<br>
Numeric expression in the range of 0 to 255.<br><br>

### Example
>`* Demonstrate CHR()`<br>
>`CLEAR ALL`<br>
>`CLOSE ALL`<br>
>`SET CONSOLE ON`<br>
>`ACTIVATE CONSOLE`<br>
>`CLEAR`<br>
>
>`? CHR(49)	&& Displays 1`<br>
>`? CHR(65)	&& Displays A`<br>
>`? CHR(97)	&& Displays a`<br>


### Return Value
Character<br>

### Note
CHR() returns a single character representing the corresponding code from the codepage table.<br>

Prior to Version 2.0, JAXBase will use the current default codepage.<br><br>

### See Also
[[ASC()]] Function<br>
[[INKEY()]] Function<br>
[[SET CODEPAGE]] Command<br>
