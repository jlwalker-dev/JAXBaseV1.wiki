CURREC(nRecNo [, lRecStatus] [, nWorkAreak | cAlias])


Status
Slated for Version 0.6

Remarks
Returns a record object directly from the current record in a JAXBase table.

Parameters
nRecNo
Numeric expression of the record to fetch.  A record number of 0 indicates the current record.

lRecStatus
If set to a value of true (.T.), returns the following properties in the Record Object.

Name | Data   Type | Description
-- | -- | --
_CURIDX | Integer | Value of the index in control. Use NDX() to get the   name.
_DELETED | Logical | A value of true (.T.) indicates the record is marked   for deletion
_RECNO | Integer | Absolute record number

nWorkArea
Numeric expression that indicates which work area to use.

cAlias
Character expression that indicates which alias to use.

Example
* Demonstrate CURVAL()
CLEAR ALL
CLOSE ALL
SET EXCLUSIVE ON
SET CONSOLE ON
ACTIVATE CONSOLE
CLEAR

USE (_JAXFolder+"data\counties")
GOTO TOP

SCATTER NAME oRec1		&& Fetch the values of record 1
oRec2=CURVAL(100,.T.)	&& Fetch the values of record 100
DISP MEMO LIKE orec*	&& Display the two records


Return Value
JAXBase Record Object

