ALTER("P", cTable, cField, cProperty, eExpression)<br>

<br>

### Remarks

<br>

### Parameters


Property Name | Description | Data type  | Supported in Version 1
 -- | -- | -- | --
Null | Null values allowed | Logical | Y
CodePg | Code page translation not allowed | Logical | N
FValid | Field validation expression | Character | N
FValidText | Field validation text | Character | N
FDefault | Field default value | eExpression | N
TValid | Table validation expression | Character | N
TValidText | Table validation text | Character | N
FieldName | Used to rename a field  | Character | Y
Insert | Insert trigger expression | Character | N
Update | Update trigger expression | Character | N
Delete | Delete trigger expression | Character | N
Comment | Table comment | Character | Y
NextVal | NextValue for autoincrement | Numeric | Y
Step | Step for autoincrement | Numeric | Y
 

<br>

### Notes
Fields 1 - 4 are not extended properties.<br>

Fields 7 - 15 are ignored in Version 1.<br>

<br>


### See Also
[[AlterTable]]<br>
[[AlterTable F]]<br>
[[AlterTable S]]<br>
[[AlterTable I]]<br>
[[AlterTable D]]<br>
[[AlterTable R]]<br>
<br>
[[SQL]] class<br>
