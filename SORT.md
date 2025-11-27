SORT TO cTable ON FieldName1 [/A | /D] [/C]
   	[, FieldName2 [/D] [/C] ...]
   	[Scope] [FOR lExpression1] 
[WHILE lExpression2]
   	[FIELDS FieldList | FIELDS LIKE Skeleton | FIELDS EXCEPT Skeleton]


Status
Slated for after Version 1.0

Remarks
Sorts the current table or cursor in the specified manner and stores the results to a table.

Parameters
TO cTable
Character literal specifying the name of the JAXBase table to save the results.

ON FieldName1
Specifies a field to use as a sort key.

/D [/C]
Modifies the sort.  /D indicates that the field is to be sorted in descending order.  /C indicates that the field is to be sorted as case insensitive.  If the field is not a character field, /C is ignored.

Scope
Specifies the range of records to use.  Only records that fall within the scope are used.  Scope clauses are: ALL, NEXT nRecords, RECORD nRecordNo, REST, and TOP nRecords.  The default scope is ALL.

FOR lExpr1
Logical expression used to filter what records are used.

WHILE lExpr2
Logical expression limiting the records used in AVERAGE while the expression is true.

FIELDS FieldList
Specifies the fields to populate from the array.

FIELDS LIKE
Specifies a field skeleton where matching fields are populated from the array.

FIELDS EXCEPT
Specifies fields to skip when populating from an array
 
Example
* Demonstrate
CLEAR ALL
CLOSE ALL
SET CONSOLE ON
ACTIVATE CONSOLE
CLEAR

USE (_JAXFolder+"data\polldata")
SORT TO P203 ON Party /D, Precinct FOR Precinct=203
USE P203
BROWSE


Note
You cannot sort on a MEMO, GENERAL, or BLOB field.

FieldName cannot be an expression.  It must be a field name.

The SORT command is quite slow compared to using indexes.

See Also
BROWSE
JAXBase Concepts: Using Indexes
JAXBase Concepts: Scope Clauses


