FCOUNT(nWOrkArea | cAlias)


Remarks
Returns the number of fields in the specified table or cursor.

Parameters
nWorkArea
Numeric expression indicating the work area to check.

cTableAlias
Character expression indicating the alias of the table to check.

Example
* Demonstrate FCOUNT()
CLEAR ALL
CLOSE ALL
SET EXCLUSIVE ON
SET CONSOLE ON
ACTIVATE CONSOLE
CLEAR

USE (_JAXFolder+"data\counties")
? FCOUNT()

Return Value
Numeric

Note
If you do not give it parameters, FCOUNT() uses the current work area.  If a work area number was specified, or no parameter give, and a table is not open then FCOUNT() will return 0.  If an alias is provided and does not exist, FCOUNT() will generate an error.

See Also
DBF() Function
FIELD() Function
FSIZE() Function
