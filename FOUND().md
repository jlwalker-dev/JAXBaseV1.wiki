FOUND([nWorkArea, cAlias])


Remarks
Returns a value of true (.T.) if the last LOCATE command, SEEK command, or SEEK() function successfully found an exact matching record.

Parameters
nWorkArea
Numeric expression indicating the work area to check.

cTableAlias
Character expression indicating the alias of the table to check.

Example
* Demonstrate FOUND()
CLEAR ALL
CLOSE ALL
SET EXCLUSIVE ON
SET CONSOLE ON
ACTIVATE CONSOLE
CLEAR
USE (_JAXFolder+"data\counties")
SET INDEX TO COUNTIES_BYSTATE
LOCATE FOR STATE="FL"
? FOUND()
SEEK "CAVENTURA"
? FOUND()


Return Value
Logical

Note
Returns a value of true (.T.) if the most recent FIND, LOCATE, SEEK or CONTINUE command was successful.  FOUND() is also affected by the SEEK() function.

If there is no table open in the work area you specify, FOUND() returns false (.F.).  If you specify an alias and it does not exist, an error is generated.

See Also
CONTINUE Comand
FIND Command
LOCATE Command
SEEK Command
SEEK() Function
EOF() Function
