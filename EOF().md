EOF([nWorkArea | cAlias])


Remarks
Returns true if the specified table is at the end of file.

Parameters




Example
* Demonstrate EOF()
CLEAR ALL
CLOSE ALL
SET EXCLUSIVE ON
SET CONSOLE ON
ACTIVATE CONSOLE
CLEAR

USE (_JAXFolder+"data\counties")
? EOF()

GOTO BOTTOM
? EOF()
SKIP
? EOF()

SKIP -1
? EOF()


Return Value
Logical

Note
EOF() returns true when the record pointer attempts to go past the last record of the file or indexed order.  For instance, when FIND(), LOCATE(), SEEK or SEEK() are unsuccessful (and SET NEAR is OFF).

See Also
BOF()
GOTO Command
SET NEAR Command
SKIP Command
