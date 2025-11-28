REPLACE FROM ArrayName | JSONVar [FIELDS fieldlist] 
[SCOPE] [FOR lExpression1] [WHILE lExpression2]
[IN nWorkArea | cAlias]


Status
Slated for Version 0.6

Remarks
Updates the fields from an array or JSON string.

Parameters
ArrayName
An array containing values to be used in the REPLACE statement.  A two-dimensional array is treated as a single dimensional array.

 JSONVar
A character variable containing a JSON string that may contain one or more rows, but only the first JSON row is used.  

FIELDS FieldList
An optional list of fields to update using the contents of the array.

Scope
Specifies the range of records to use.  Only records that fall within the scope are used.  Scope clauses are: ALL, NEXT nRecords, RECORD nRecordNo, REST, and TOP nRecords.  The default scope is ALL.

FOR lExpr1
Logical expression used to filter what records are used.

WHILE lExpr2
Logical expression limiting the records used in AVERAGE while the expression is true.


 
Example
* Demonstrate REPLACE FROM
CLEAR ALL
CLOSE ALL
SET CONSOLE ON
ACTIVATE CONSOLE
CLEAR

DIMENSION aRec[3]
aRec[1]='John Smith'
aRec[2]=30
aRec[3]='R'

CREATE TABLE TEST1 (Name C(20), Age I)
APPEND BLANK
REPLACE FROM ARRAY

APPEND BLANK
JSONStr=[{Name:"Jane Doe", Age:28, Balance:147.18}]
REPLACE FROM JSONStr



Note
If the array has more elements than the list of fields to replace, the extra elements are ignored.  If a two-dimensional array contains 6 elements and the REPLACE statement has four fields, then the first four elements in the two-dimensional array are used.

If the number of fields to replace is greater than the number of elements in the array, the extra fields are not updated.

If an array element data type is not compatible with the data type of the corresponding field, an error is generated.

Arrays are limited to available memory.

Only matching field names are used when updating the fields in the REPLACE statement.


See Also
GATHER Command
INSERT Command
SCATTER Command
JAXBase Concepts: Scope Clauses
