ALTER(cCode, cTable, ...)<br>

<br>

**[[AlterTable F]] - Add or Update Field**<br>
ALTER("F", cTable, cField, cType, nLen, nDec)<br>

**[[AlterTable P]] - Alter Field Extended Property**<br>
ALTER("P", cTable, cField, cProperty, eExpression)<br>

**[[AlterTable I]] - Alter or Add Index**<br>
ALTER("I", cTable, cIndexName, cExpression)<br>

**[[AlterTable S]] - Alter Structure**<br>
ALTER("S", cTable, aStructure)<br>

**[[AlterTable D]] - Delete Field**<br>
ALTER("D",cTable,cField)<br>

**[[AlterTable R]] - Remove Index**<br>
ALTER("R",cTable,cIndex)<br>

<br>

### Remarks
The ALTERTABKE method allows you to make the same standard changes to tables across all SQL engines without concern for SQL syntax.<br>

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
S | Update entire table structure using an array of field descriptions

<br>

### Examples
	
	ALTER("T","addresses","address","V",50,0)
	ALTER("P","addresses","name","null",false)
	ALTER("I","addresses","name","upper(name)")

<br>

### Notes
See the related pages for more information on each command type.<br>

<br>

### See Also
[[SQL]] class<br>
