OPEN A DBF
USE [[cDatabase!]cTable] [IN nWorkArea [SESSION nSessionID]] [ALIAS cAlias]
[INDEX cIndex [ASCENDING | DESCENDING][, cIndex...]]
[AGAIN] [EXCLUSIVE|SHARED] [NOUPDATE] 


RETRIEVE DATA FROM A SQL TABLE (Slated for Version 1.0)
USE cDbName!Table [IN nWorkArea] [ALIAS cAlias] [WHERE lExpression] [NOUPDATE]

Status
ALIAS is slated for Version 0.6
INDEX, SHARED are slated for Version 0.8
AGAIN, NOUPDATE are slated for Version 1.0

Remarks
The first command opens a local DBF table while the second command retrieves records from a SQL database table.

Parameters
cDatabase!
Including a character literal for a database followed by an exclamation point indicates that the table to use is in a currently open SQL connection using that name.

cTable
Character literal of table to open.

IN nWorkArea
Numeric work area literal of table to use. 0 is current.

ALIAS cAlias
Character literal of alias to use for table or cursor.

SESSION nSessionID
Numeric session ID. 0 is current.

INDEX cIndex [ASCENDING | DESCENDING] [, cIndex…]
Character literal of one or more indexes to use and optionally set each to ASCENDING (default) or DESCENDING.

WHERE
Slated for Version 1.0

 
AGAIN
A DBF cannot be opened more than once unless it is SHARED and you use the AGAIN keyword on the subsequent USE commands.

EXCLUSIVE
Open the table for exclusive access.  Required if SET EXCLUSIVE is OFF and you do not wish to share the table.

SHARED
Open the table for shared access.  Required if SET EXCLUSIVE is ON and you wish to share the table.

NOUPDATE
Opens the table for READONLY access.


Example
* Demonstrate
CLEAR ALL
CLOSE ALL
SET CONSOLE ON
ACTIVATE CONSOLE
CLEAR

USE (_JAXFolder+"data\polldata") ALIAS Polls
? ALIAS()
? DBF()
? RECNO()
? RECCOUNT()
