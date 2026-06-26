ALTER("P", cTable, cField, cProperty, eExpression)<br>

<br>

### Remarks

<br>

### Parameters


Property Name | Description | Data type  | Supported in Version 1
 -- | -- | -- | --
Null | Null values allowed | Logical | Y
CodePg | Code page translation not allowed | Logical | N
Comment | Table comment | Character | Y
DeleteTrigger | Delete trigger expression | Character | N
FieldDefault | Field default value | eExpression | N
FieldDecimal | Used to change the number of decimals in a numeric field | Y 
FieldLength | Used to change the field length | Numeric | Y
FieldName | Used to rename a field  | Character | Y
FieldType | Used to change a field's data type | Character | Y
FieldValid | Field validation expression | Character | N
FieldValidText | Field validation text | Character | N
InsertTrigger | Insert trigger expression | Character | N
NextVal | NextValue for autoincrement | Numeric | Y
Step | Step for autoincrement | Numeric | Y
TableValid | Table validation expression | Character | N
TableValidText | Table validation text | Character | N
UpdateTrigger | Update trigger expression | Character | N
 

<br>

### Notes
**WARNING**: If conversion causes data to be lost or truncated, but the conversion is valid and does not raise an error, data may be lost.  Always back up your table before altering the Type, Length, or Decimal precision.<br>

When altering the field length, character fields will truncated without raising an error.  Numeric values that are out of range of the field will raise an error, causing the ALTERTABLE command to fail.<br>

When altering a field's type, JAXBase will attempt to convert the value to the new type.  The following table reflects the supported supported conversions.  Unsupported conversions will cause the ALTERTABLE command to fail.<br>


Original Type(s) | New Type(s) | Conversion
-- | -- | --
C, V, Q | L | "Y", ".T.", or "T" are converted to true (.T.) while all other values are converted to false (.F.)
C, V, Q | D | An attempt will be made to convert the Character data to a Date value.  Failing that, if the field supports nulls, then a null is inserted.  Otherwise, the minimum SQL date is used.
C, V, Q | T | An attempt will be made to convert the Character data to a DateTime value.  Failing that, if the field supports nulls, then a null is inserted.  Otherwise, the minimum SQL DateTime is used.
C, V, Q | N, B,Y,F,I | A straight VAL() conversion will either produce the correct numeric value or 0.
C, V, Q | M, W | The character data will be placed into the memofield or blob
| | 
N,B,Y,F,I | C, V, Q, M, W | The numeric value will be converted to a string
N,B,Y,F,I | N,B,Y,F,I | A standard numeric conversion will occur.  If the value is out of bounds for the target data type and the field supports null, then null is used as the value.  Otherwise, 0 will be used. 
| |
D | T | The Date will be converted to a DateTime value with midnight (00:00:00) added as the time
D | C, M, W | The Date will be converted to a string in the SQL format YYYY-MM-DD
| |
T | D | The DateTime will be truncated to a Date only value
T | C, M, W | The DateTime will be converted to the SQL format YYYY-MM-DDTHH:MM:SS using the 24-hour format
| |
L | C, V, Q, M, W | The .T. and .F. values will be converted to ".T." and ".F."
L | N, B,Y,F,I | The .T. and .F. values will be converted to 1 and 0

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
