DO WHILE lExpression
	Commands
	[LOOP]
	[EXIT]
ENDDO


Parameters
lExpression
Specifies a logical expression whose value determines whether the commands between DO WHILE and ENDDO are executed. If lExpression evaluates to true (.T.), the set of commands are executed, otherwise control is passed to the first command following the ENDDO. 

Commands
Specifies the set of JAXBase commands to be executed if lExpression evaluates to true (.T.). 

LOOP
Returns program control directly back to DO WHILE. The LOOP command can be placed anywhere between DO WHILE and ENDDO. 

EXIT
Transfers program control from within the DO WHILE loop to the first command following ENDDO. EXIT can be located anywhere between DO WHILE and ENDDO. 

ENDDO
Indicates the end of the DO WHILE and transfers control back to the DO WHILE command.

Example
* Demonstrate DO WHILE/ENDDO
CLEAR ALL
CLOSE ALL
SET CONSOLE ON
ACTIVATE CONSOLE
CLEAR
USE (_JAXFolder+"data\polldata")

LOCATE FOR Precinct=203
DO WHILE Precinct=203 AND NOT EOF()
	? Name,Age,Party
	SKIP
ENDDO

 
Note
Commands between DO WHILE and ENDDO are executed for as long as the logical expression lExpression remains true (.T.). Each DO WHILE statement must have a corresponding ENDDO statement.

Comments can be placed after DO WHILE and ENDDO on the same line. The comments are ignored during program compilation and execution.

See Also
IF/ELSEIF/ELSE/ENDIF
DO CASE/CASE/OTHERWISE/ENDCASE
DO/UNTIL
FOR/ENDFOR
FOREACH/ENDFOR
