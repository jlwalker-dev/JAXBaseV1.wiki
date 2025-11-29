CHRTRAN(cExpression, cSearchExpression, cReplacementExpression)


Remarks
Replaces letters in cExpression based on cSearchExpression and cReplacementExpression.

Parameters
cExpression
Character expression that will be modified by the CHRTRAN() function.

cSearchExpression
Character expression holding the characters that will be modified.

cReplacementExpression
Character expression containing the characters that will replace the cSearchExpression characters in the cExpression.

Example
* Demonstrate CHRTRAN()
CLEAR ALL
CLOSE ALL
SET EXCLUSIVE ON
SET CONSOLE ON
ACTIVATE CONSOLE
CLEAR

? CHRTRAN("Moby Dick","oi","0!") 		&& Displays M0by D!ck
? CHRTRAN(">   PASSWORD   <"," AO","")	&& Displays >PSSWRD<


Return Value
Character

Note
cSearchExpression and cReplacementExpression are matched up character by character from left to right.  If cReplacementExpression is not as long as cSearchExpression, then the characters in cSearchExpression that have no match are removed from cExpression.

See Also
CHRTRANC( ) Function
STRTRAN( ) Function
Creating Character Expressions
