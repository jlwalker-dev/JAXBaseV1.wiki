DO WHILE lExpression<br>
&nbsp;&nbsp;&nbsp;&nbsp;Commands<br>
&nbsp;&nbsp;&nbsp;&nbsp;[LOOP]<br>
&nbsp;&nbsp;&nbsp;&nbsp;[EXIT]<br>
ENDDO<br>


### Parameters
**lExpression**<br>
Specifies a logical expression whose value determines whether the commands between DO WHILE and ENDDO are executed. If lExpression evaluates to true (.T.), the set of commands are executed, otherwise control is passed to the first command following the ENDDO. <br>

**Commands**<br>
Specifies the set of JAXBase commands to be executed if lExpression evaluates to true (.T.). <br>

**LOOP**<br>
Returns program control directly back to DO WHILE. The LOOP command can be placed anywhere between DO WHILE and ENDDO. <br>

**EXIT**<br>
Transfers program control from within the DO WHILE loop to the first command following ENDDO. EXIT can be located anywhere between DO WHILE and ENDDO. <br>

**ENDDO**<br>
Indicates the end of the DO WHILE and transfers control back to the DO WHILE command.<br><br>

### Example
>`* Demonstrate DO WHILE/ENDDO`<br>
>`CLEAR ALL`<br>
>`CLOSE ALL`<br>
>`SET CONSOLE ON`<br>
>`ACTIVATE CONSOLE`<br>
>`CLEAR`<br>
>`USE (_JAXFolder+"data\polldata")`<br>
>
>`LOCATE FOR Precinct=203`<br>
>`DO WHILE Precinct=203 AND NOT EOF()`<br>
>`	? Name,Age,Party`<br>
>`	SKIP`<br>
>`ENDDO`<br>

 
### Note
Commands between DO WHILE and ENDDO are executed for as long as the logical expression lExpression remains true (.T.). Each DO WHILE statement must have a corresponding ENDDO statement.<br>

Comments can be placed after DO WHILE and ENDDO on the same line. The comments are ignored during program compilation and execution.<br><br>

### See Also
[[IF/ELSEIF/ELSE/ENDIF]]<br>
[[DO CASE/CASE/OTHERWISE/ENDCASE]]<br>
[[DO/UNTIL]]<br>
[[FOR/ENDFOR]]<br>
[[FOREACH/ENDFOR]]<br>
