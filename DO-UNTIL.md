DO
    Commands
    [EXIT]
    [LOOP]
UNTIL lExpression


Remarks
Executes a block of code at least once and continues to execute the block of code until the lExpression resolves as True (.T.)
Parameters
lExpression
Specifies a logical expression whose value determines whether the commands between DO and UNTIL are executed.  While lExpression evaluates to true (.T.), the set of commands are executed. 

Commands
Specifies the set of commands to be executed as long as lExpression evaluates to true (.T.). 

LOOP
Sends program control directly to UNTIL. LOOP can be placed anywhere between DO and UNTIL. 

EXIT
Transfers program control from within the DO loop to the first command following UNTIL.  EXIT can be placed anywhere between DO and UNTIL. 

Example
In the following example, the program reads in a text file and prints out each line until a period is found.  A DO/UNTIL is most useful when you need to perform a process at least once, or where you may need to duplicate code outside of a while loop to finish processing left over information.

CLEAR ALL
CLOSE ALL

I=1
A=FILETOSTR(“test.txt”)
DO
    B=MLINE(A,I)
    ? B
UNTIL “.” $ B

 
Note
The code between DO and UNTIL will be executed once and then the UNTIL is evaluated to determine if control is passed back to the DO command.

See Also
DO WHILE/ENDDO Command
FOR/ENDFOR Command
FOREACH/ENDFOR Command
SCAN/ENDSCAN Command
