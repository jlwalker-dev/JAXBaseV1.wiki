ALTER("P", cTable, cField, cProperty, eExpression)<br>

<br>

### Remarks
Allows you to alter certain field properties.<br>

<br>

### Parameters


Property Name | Description | Data type  | Supported in Ver 1.0*
 -- | -- | -- | --
Null | Null values allowed | Logical | Y
CodePg | Code page translation not allowed | Logical | N
Comment | Field comment | Character | Y
DeleteTrigger | Delete trigger expression | Character | N
FieldDefault | Field default value | eExpression | N
FieldDecimal | Used to change the number of decimals in a numeric field | Numeric | Y 
FieldWidth | Used to change the field length | Numeric | Y
FieldName | Used to rename a field  | Character | Y
FieldType | Used to change a field's data type | Character | N
FieldValid | Field validation expression | Character | N
FieldValidText | Field validation text | Character | N
InsertTrigger | Insert trigger expression | Character | N
NextVal | NextValue for autoincrement | Numeric | Y
Step | Step for autoincrement | Numeric | Y
TableValid | Table validation expression | Character | N
TableValidText | Table validation text | Character | N
UpdateTrigger | Update trigger expression | Character | N
 
_* Support for several properties will be added after Version 1.0 is released._
<br>

### Notes
**WARNING**: Always back up your data before altering the table structure.<br>

<br>


### See Also
[[AlterTable]]<br>
[[AlterTable F]]<br>
[[AlterTable I]]<br>
[[AlterTable D]]<br>
[[AlterTable R]]<br>
<br>
[[SQL]] class<br>
