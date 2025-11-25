DO CASE<br>
&nbsp;&nbsp;&nbsp;&nbsp;CASE lExpression1<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[commands]<br>
&nbsp;&nbsp;&nbsp;&nbsp;[CASE lExpression2]<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[commands]<br>
&nbsp;&nbsp;&nbsp;&nbsp;...<br>
&nbsp;&nbsp;&nbsp;&nbsp;[OTHERWISE]<br>
ENDCASE<br>


### Remarks
The CASE structure allows you to specify a block of code to run based on the first logical expression evaluating to True (.T.) or failing that executing the OTHERWISE code block.  

### Example
>`* User will enter a number and the appropriate`<br>
>`* case or otherwise block will execute`<br>
>`*`<br>
>`SET CONSOLE ON`<br>
>`A=INPUTBOX("Give me a number between 1 and 5")`<br>
>`I = VAL(A)`<br>
>`CASE`<br>
>`	CASE I=1`<br>
>`		? "You entered 1"`<br>
>`	CASE I<3`<br>
>`		? "You entered 2"`<br>
>`	CASE I<6`<br>
>`		? "You entered ",I`<br>
>`	OTHERWISE`<br>
>`		? "I said a number between 1 and 5!"`<br>
>`ENDCASE`<br>


### Note
Only the commands following the first CASE clause that evaluates to True (.T.) are executed, or the commands following the DEFAULT if they all fail.<br>

After the selected block of code is executed, control is passed to the command following the ENDCASE statement.<br>

If no case expression evaluates to True (.T.) and there is no OTHERWISE command, then control is passed to the command following the ENDCASE.<br>

### See Also
[[FOR/ENDFOR]] Command <br>
[[FOREACH/ENDFOR]] Command <br>
[[IF/ENDIF]] Command <br>
[[DO/UNTIL]] Command <br>
[[DO WHILE/ENDDO]] Command <br>
