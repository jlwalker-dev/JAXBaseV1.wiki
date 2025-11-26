EXIT<br>

### Remarks
The EXIT command transfers control to the command immediately after the current FOR, WHILE, SCAN, DO UNTIL, or TRY/CATCH/ENDTRY/FINALLY structures.<br><br>

### Example
>`* Demonstrate EXIT`<br>
>`CLEAR ALL`<br>
>`CLOSE ALL`<br>
>`SET CONSOLE ON`<br>
>`ACTIVATE CONSOLE`<br>
>`CLEAR`<br>
>
>`FOR i = 1 TO 17`<br>
>`	IF i < 10`<br>
>`		? i`<br>
>`	ELSE`<br>
>`		? "EXIT!"`<br>
>`		EXIT`<br>
>`	ENDIF`<br>
>`ENDFOR`<br>


### See Also
[[DO WHILE/ENDDO]] Command<br>
[[FOR EACH/ENDFOR]] Command<br>
[[FOR/ENDFOR]] Command<br>
[[SCAN/ENDSCAN]] Command<br>
[[TRY/CATCH/ENDTRY/FINALLY]] Command<br>
