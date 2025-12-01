LIKE(cExpression1, cExpression2)


Status
Slated for Version 0.6

Remarks
Returns true (.T.) if one character expression matches the other.

Parameters
cExpression1
Compare this expression with cExpression2.  cExpression1 may contain wildcards * and ?.

cExpression2
The character expression to compare against.

Example
* Demonstrate 
CLEAR ALL
CLOSE ALL
SET EXCLUSIVE ON
SET CONSOLE ON
ACTIVATE CONSOLE
CLEAR

? LIKE("abc*","abcdef")	&& Returns .T.
? LIKE("abc*f","abcdef")	&& Returns .T.
? LIKE("ab?def","abcdef")	&& Returns .T.
? LIKE("ab?","abcdef")	&& Returns .F.


Return Value
Logical

 
Note
LIKE() returns true (.T.) if cExpression1 matches cExpression2.

Trailing blanks in cExpression1 are used in the comparison.

The wildcard ? matches any single character while * matches any number of characters.  You can mix wildcards together in any combination.


See Also
$ Operator
AT() Function
ATC() Function
OCCURS() Function
RAT() Function
LIKEC() Function
