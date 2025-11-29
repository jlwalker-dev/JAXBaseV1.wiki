BOF([nWorkArea | cTableAlias])


Remarks
Returns logical .T. when record pointer is at the beginning of the table.

Parameters
nWorkArea
Numeric expression indicating the work area to check.

cTableAlias
Character expression indicating the alias of the table to check.

Example
* Demonstrate BOF()
CLEAR ALL
CLOSE ALL
SET EXCLUSIVE ON
SET CONSOLE ON
ACTIVATE CONSOLE
CLEAR

USE (_JAXFolder+"data\counties")
INDEX ON NAME TO COUNTIES_NAME

GOTO BOTTOM
? RECNO(),BOF()

WHILE NOT BOF()
	Skip -1
ENDDO

? RECNO(),BOF()


Return Value
Logical
Note
BOF() returns true (.T.) if you try to move the record pointer above the top record.  If an index is in effect, the top record may not be the first record in the table.  BOF() accurately represents the new indexed top of file.
See Also
EOF() Function
FEOF() Function
