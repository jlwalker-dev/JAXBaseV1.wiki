CHRTRAN(cExpression, cSearchExpression, cReplacementExpression)<br>


### Remarks
Replaces letters in cExpression based on cSearchExpression and cReplacementExpression.<br><br>

### Parameters
**cExpression**<br>
Character expression that will be modified by the CHRTRAN() function.<br>

**cSearchExpression**<br>
Character expression holding the characters that will be modified.<br>

**cReplacementExpression**<br>
Character expression containing the characters that will replace the cSearchExpression characters in the cExpression.<br><br>

### Example
>`* Demonstrate CHRTRAN()`<br>
>`CLEAR ALL`<br>
>`CLOSE ALL`<br>
>`SET CONSOLE ON`<br>
>`ACTIVATE CONSOLE`<br>
>`CLEAR`<br>
>
>`? CHRTRAN("Moby Dick","oi","0!") 		&& Displays M0by D!ck`<br>
>`? CHRTRAN(">   PASSWORD   <"," AO","")	&& Displays >PSSWRD<`<br>


### Return Value
Character<br><br>

### Note
cSearchExpression and cReplacementExpression are matched up character by character from left to right.  If cReplacementExpression is not as long as cSearchExpression, then the characters in cSearchExpression that have no match are removed from cExpression.<br><br>

### See Also
[[CHRTRANC()]] Function
[[STRTRAN()]] Function

