LOOP<br>

### Remarks
Transfers control to the end of the FOR, WHILE, SCAN, or UNTIL structure.<br>

### Example
>`* Demonstrate LOOP`<br>
>`CLEAR ALL`<br>
>`CLOSE ALL`<br>
>`SET CONSOLE ON`<br>
>`ACTIVATE CONSOLE`<br>
>`CLEAR`<br>
>
>`FOR i = 1 TO 17`<br>
>`	IF i = 5`<br>
>`		LOOP`<br>
>`	ENDIF`<br>
>
>`	? i`<br>
>`ENDFOR`<br>


### See Also
[[DO WHILE/ENDDO]] Command<br>
[[FOR EACH/ENDFOR]] Command<br>
[[FOR/ENDFOR]] Command<br>
[[SCAN/ENDSCAN]] Command<br>
[[TRY/CATCH/ENDTRY/FINALLY]] Command<br>
