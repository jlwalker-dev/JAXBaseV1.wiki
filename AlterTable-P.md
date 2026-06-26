ALTER("P", cTable, cField, cProperty, eExpression)<br>

<br>

### Remarks

<br>

### Parameters


Column | Property Name | Description | Data type  
 -- | -- | -- | --
_1_ | | _Field name_ | _Character_
_2_ | | _Field type_ | _Character_
_3_ | | _Field width_ | _Numeric_
_4_ | | _Decimal places_ | _Numeric_
5 | Null | Null values allowed | Logical
6 | CodePg | Code page translation not allowed | Logical
7 | FValid | Field validation expression | Character
8 | FValidText | Field validation text | Character
9 | FDefault | Field default value | Character
10 | TValid | Table validation expression | Character
11 | TValidText | Table validation text | Character
12 | TableName | Long table name | Character
13 | Insert | Insert trigger expression | Character
14 | Update | Update trigger expression | Character
15 | Delete | Delete trigger expression | Character
16 | Comment | Table comment | Character
17 | NextVal | NextValue for autoincrementing | Numeric
18 | Step | Step for autoincrementing | Numeric
 

<br>

### Notes
Fields 1 - 4 are not extended properties.<br>

Fields 7 - 11 and 13 - 15 are ignored in Version 1.<br>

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
