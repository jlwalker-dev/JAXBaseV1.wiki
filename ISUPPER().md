ISUPPER(cExpression [,lAll [,cIgnore]])


Status
Slated for Version 0.6

Remarks
Returns a value of true if the checked characters in the string are alpha and upper case.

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

? ISUPPER("ABCd")				&& Returns .F.
? ISUPPER("ABCD",.T.)			&& Returns .T.
? ISLOWER("ALPHA-NUMERIC",.T.,"-")	&& Returns .T.

Return Value
Logical

 
Note
A non-alpha character or lower-case alpha character found during the check, returns false (.F.). 

If lAll is true (.T.), then all characters are checked, otherwise just the first character.

If cIgnore is omitted, all characters are checked, otherwise if lAll is .F. then the first character that is not ignored will be checked and if lAll is .T. then all characters that are not in cIgnore are checked.  

See Also
ISALPHA() Function
ISUPPER() Function
LOWER() Function
UPPER() Function
