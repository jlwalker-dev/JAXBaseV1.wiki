ISLOWER(cExpression [,lAll [,cIgnore]])


Status
Slated for Version 0.6

Remarks
Returns a value of true if the checked characters in the string are alpha and lower case.

Parameters
cExpresssion
Character expression to check.

lAll
Logical expression indicating if all characters should be checked (default is .F.)

cIgnore
Character expression indicating which characters should be ignored (default is empty string).

Example
* Demonstrate 
CLEAR ALL
CLOSE ALL
SET EXCLUSIVE ON
SET CONSOLE ON
ACTIVATE CONSOLE
CLEAR

? ISLOWER("aBCD")				&& Returns .T.
? ISLOWER("aBCD",.T.)			&& Returns .F.
? ISLOWER("alpha-numeric",.T.,"-")	&& Returns .T.


Return Value
Logical

 
Note
If a non-alpha character or an upper-case alpha character is found during the check, a value of false (.F.) is returned. 

If lAll is true (.T.), then all characters are checked, otherwise just the first character.

If cIgnore is omitted, all characters are checked, otherwise if lAll is .F. then the first character that is not ignored will be checked and if lAll is .T. then all characters that are not in cIgnore are checked.  

See Also
ISALPHA() Function
ISUPPER() Function
LOWER() Function
UPPER() Function
