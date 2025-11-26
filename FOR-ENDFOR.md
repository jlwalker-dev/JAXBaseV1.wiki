FOR cVar = nStart TO nEnd [STEP nStep]<br>
&nbsp;&nbsp;&nbsp;&nbsp;[EXIT]<br>
&nbsp;&nbsp;&nbsp;&nbsp;[LOOP]<br>
ENDFOR<br>

### Status
Slated for Version 1.0<br><br>

### Remarks
The FOR/ENDFOR loop allows you to execute the same code until the numeric end expression is reached.<br><br>

### Parameters
**cVar**<br>
Character literal of the variable to create or overwrite for incrementing through the FOR loop<br>

**nStart**<br>
Numeric expression of the starting value.<br>

**nEnd**<br>
Numeric expression of the ending value.<br>

**nStep**<br>
Numeric expression of the incremental value.  A positive value increments nStart up while a negative value decrements nStart down. <br>


### Example
>`* Demonstrate FOR LOOP`<br>
>`CLEAR ALL`<br>
>`CLOSE ALL`<br>
>`SET CONSOLE ON`<br>
>`ACTIVATE CONSOLE`<br>
>`CLEAR`<br>
>
>`FOR I = 10 to 1 STEP -1`<br>
>`	IF I=2`<br>
>`		LOOP`<br>
>`	ENDIF`<br>
>
>`	? I`<br>
>`ENDFOR`<br>


 
### Note
When the for loop is first executed, the numeric starting expression is placed into the variable and the numeric end expression along with the numeric step value (if missing, the value is 1) are recorded. <br>

If the step value is positive, then as long as the variable’s value is not greater than the end expression’s original value, looping will continue.<br>

If the step value is negative, then as long as the variable’s value is not less than the end expression’s original value, looping will continue.<br>

If the step value is zero (0) then looping will continue unless an EXIT command is encountered.<br>

If an EXIT command is executed, the loop is exited and the code following the ENFOR is executed.<br>

If a LOOP command is executed, control is passed to the ENDFOR.<br>

When the ENFOR is executed, control is passed to the FOR statement.  The variable will be incremented by the numeric step value.  If the variable’s value is out of range for the numeric end expression, then control is passed to the command following the ENDFOR, otherwise the loop’s code is executed again.<br><br>

### See Also
[[DO/UNTIL]]<br>
[[DO WHILE/ENDDO]]<br>
[[FOREACH/ENDFOR]]<br>
[[SCAN/ENDSCAN]]<br>
