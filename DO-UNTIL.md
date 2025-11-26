DO<br>
&nbsp;&nbsp;&nbsp;&nbsp;Commands<br>
&nbsp;&nbsp;&nbsp;&nbsp;[EXIT]<br>
&nbsp;&nbsp;&nbsp;&nbsp;[LOOP]<br>
UNTIL lExpression<br>


### Remarks
Executes a block of code at least once and continues to execute the block of code until the lExpression resolves as True (.T.)<br><br>

### Parameters
**lExpression**<br>
Specifies a logical expression whose value determines whether the commands between DO and UNTIL are executed.  While lExpression evaluates to true (.T.), the set of commands are executed. <br><br>

**Commands**<br>
Specifies the set of commands to be executed as long as lExpression evaluates to true (.T.). <br><br>

**LOOP**<br>
Sends program control directly to UNTIL. LOOP can be placed anywhere between DO and UNTIL. <br><br>

**EXIT**<br>
Transfers program control from within the DO loop to the first command following UNTIL.  EXIT can be placed anywhere between DO and UNTIL. <br><br>

### Example
In the following example, the program reads in a text file and prints out each line until a period is found.  A DO/UNTIL is most useful when you need to perform a process at least once, or where you may need to duplicate code outside of a while loop to finish processing left over information.<br>

>`CLEAR ALL`<br>
>`CLOSE ALL`<br>
>
>`I=1`<br>
>`A=FILETOSTR(“test.txt”)`<br>
>`DO`<br>
>`    B=MLINE(A,I)`<br>
>`    ? B`<br>
>`UNTIL “.” $ B`<br>

 
### Note
The code between DO and UNTIL will be executed once and then the UNTIL is evaluated to determine if control is passed back to the DO command.<br>

### See Also
[[DO WHILE/ENDDO]] Command<br>
[[FOR/ENDFOR]] Command<br>
[[FOREACH/ENDFOR]] Command<br>
[[SCAN/ENDSCAN]] Command<br>
