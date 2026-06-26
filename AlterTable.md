ALTERTABLE(cCode, cTable, ...)<br>

<br>

**[[AlterTable F]] - Add Field**<br>
ALTERTABLE("F", cTable, cField, cType, nLen, nDec)<br>

**[[AlterTable P]] - Alter Field Extended Property**<br>
ALTERTABLE("P", cTable, cField, cProperty, eExpression)<br>

**[[AlterTable I]] - Alter or Add Index**<br>
ALTERTABLE("I", cTable, cIndexName, cFields, cAttributes)<br>

**[[AlterTable D]] - Delete Field**<br>
ALTERTABLE("D",cTable,cField)<br>

**[[AlterTable R]] - Remove Index**<br>
ALTERTABLE("R",cTable,cIndex)<br>

<br>

### Remarks
The ALTERTABLE method allows you to make the same standard changes to tables across all SQL engines without concern for the underlying SQL syntax.<br>

<br>

### Parameters
**cCode**<br>
Code that indicates the action to execute.<br>

cCode | Description
 -- | --
I | Add or alter Index
P | Alter extended property for field
F | Add or alter Field 
D | Drop field
R | Remove index

See the related pages for more information on each command type.<br>

<br>

### See Also
[[SQL]] class<br>
