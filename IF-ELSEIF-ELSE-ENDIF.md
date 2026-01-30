IF lExpression<br>
&nbsp;&nbsp;&nbsp;&nbsp;[Command block]<br>
[ELSEIF lExpression<br>
&nbsp;&nbsp;&nbsp;&nbsp;[Command block]<br>
[ELSE<br>
&nbsp;&nbsp;&nbsp;&nbsp;[Command block]<br>
ENDIF<br>


### Remarks
The IF/ELSEIF/ELSE/ENDIF structure allows for rapid decision making on what code to execute.<br>

### Parameters
**lExpression**<br>
Expression to check.  If it evaluates to true (.T.) then the command block for the IF is executed.<br>

**ELSEIF lExpression**<br>
Another IF expression to check.  If it evaluates to true (.T.) then the command block for that ELSEIF is executed.<br>

**ELSE**<br>
If the IF expression and any ELSEIF expressions evaluate to false (.F.), then the ELSE block, if it exists, is executed.<br>

**Command Block**<br>
One or more JAXBase commands to execute.<br><br>

### Example
>`* Demonstrate IF statement`<br>
>`CLEAR ALL`<br>
>`CLOSE ALL`<br>
>`SET CONSOLE ON`<br>
>`ACTIVATE CONSOLE`<br>
>`CLEAR`<br>
>
>`IF 1=2`<br>
>`	? "That's not right!"`<br>
>`ELSEIF 2=3`<br>
>`	? "That's still not right"`<br>
>`ELSE`<br>
>`	? "Everything is great!"`<br>
>`ENDIF`<br>

 
### Note
ELSEIF allows you to change:<br>

>`IF Expression`<br>
>`ELSE `<br>
>`IF Expression`<br>
>`	ELSE`<br>
>`		IF Expression`<br>
>`		ENDIF`<br>
>`	ENDIF`<br>
>`ELSE`<br>
>`ENDIF`<br>

<br>To something that looks like:<br>

>`IF lExpression`<br>
>`ELSEIF lExpression`<br>
>`ELSEIF lExpression`<br>
>`ELSE`<br>
>`ENDIF`<br>

### See Also
[[CASE/OTHERWISE/ENDCASE]]<br>
[[DO/WHILE]]<br>
[[DO/UNTIL]]<br>
[[FOR/ENDFOR]]<br>
[[FOREACH/ENDFOR]]<br>
