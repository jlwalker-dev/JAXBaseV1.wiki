? [eExpression1] [, eExpression2...]

### Remarks
Sends a carriage return followed by the comma-delimited expression list to the console window, if open.  <br>

### Parameters
eExression1 [,  eExpression2…]<br>
Expressions to send to the console or alternate device.<br>


### Example
A=4<br>
B=7<br>
? “Hello”<br>
? A,B,B+A<br>

### Note
The ? command first sends a text line terminator (Windows characters 0x0A and 0x0D, Linux character 0x0D) before displaying any expressions.  The expressions are separated by commas, and each comma adds a space to the displayed text.<br>

If SET ALTERNATE or SET PRINT is turned on, then it will be sent to either or both of those two devices.  If the console window is not open and ALTERNATE and PRINT is set off, the information is lost.<br>


***


?? [eExpression1] [, eExpression2...]


### Remarks
Sends the comma delimited expression list to the console window, if open.<br>

### Parameters
eExression1 [,  eExpression2…]
Expressions to send to the console or alternate device.<br>


### Example
A=4<br>
B=7<br>
? “Hello”<br>
?? A,B,B+A<br>

### Note
Unlike the ? command, the ?? command begins to display expressions at the current cursor location.  The expressions are separated by commas, and each comma adds a space to the displayed text.<br>

If SET ALTERNATE or SET PRINT is turned on, then it will be sent to either or both of those two devices.  If the console window is not open, and ALTERNATE and PRINT are set off, the information is lost.<br>



