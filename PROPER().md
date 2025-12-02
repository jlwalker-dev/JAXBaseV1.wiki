PROPER(cExpression)


Status
Slated for Version 0.6

Remarks
Changes the characters in cExpression to proper case

Parameters
cExpression
Character expression to change to proper case where the start of each word is capitalized, as in a person's name.

Example
* Demonstrate 
CLEAR ALL
CLOSE ALL
SET EXCLUSIVE ON
SET CONSOLE ON
ACTIVATE CONSOLE
CLEAR

? PROPER("ALTER EGO")

Return Value
Charcter

See Also
ISALPHA() Function
ISLOWER() Function
ISUPPER() Function
LOWER() Function
UPPER() Function
