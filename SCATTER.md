SCATTER TO ARRAY ArrayName | MEMVAR | NAME ObjectName | JSON varName
[FIELDS FieldNameList | FIELDS LIKE Skeleton | FIELDS EXCEPT Skeleton]
  	[ADDITIVE] | [MEMO] | [BLANK]


Status
Slated for Version 0.8
Remarks
Moves information from the current record to memory.

Abbreviation
SCAT

Parameters
TO ARRAY cArrayName
Copies specified fields to an array.  If the ADDITIVE keyword exists, an error is generated.

MEMVAR
Memory variables are created to hold the fields in the current record.  If the memory variables already exist, the are overwritten.

NAME cObject
The current fields are moved to an object based on the EMPTY class.

JSON cExpression
Places field information into a JSON string.

FIELDS FieldList
Specifies the fields to populate from the array.

FIELDS LIKE
Specifies a field skeleton where matching fields are populated from the array.

FIELDS EXCEPT
Specifies fields to skip when populating from an array

MEMO
Memo, general, and blob fields are usually ignored with SCATTER unless the MEMO keyword is included. Arrays cannot be used with the MEMO keyword.

 
BLANK
Creates or updates the memory objects with empty values instead of field values.

ADDITIVE
Adds the fields to the memory objects.  If the memory variable or object exists, it is overwritten.  If it does not exist, it is created.  You cannot use ADDITIVE with arrays.

Example
* Demonstrate
CLEAR ALL
CLOSE ALL
SET CONSOLE ON
ACTIVATE CONSOLE
CLEAR

USE (_JAXFolder+"data\polldata")
SCATTER NAME oInfo
SCATTER JSON cInfo

DISPLAY MEMORY LIKE ?Info


Note
You must have ARRAY, MEMVAR, NAME, or JSON after TO to specify where to save the requested fields.
When scattering to an array, if the ARRAY does not exist, it is created with the corresponding columns.  If the array name does exist, it is overwritten.

You can only SCATTER one row at a time.

See Also
REPLACE Command
GATHER Command
