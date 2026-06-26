**Add or Update Field**<br>
ALTER("F", cTable, cField, cType, nLen, nDec)<br>

**Alter Field Extended Property**<br>
ALTER("P", cTable, cField, cProperty, eExpression)<br>

**Alter or Add Index**<br>
ALTER("I", cTable, cIndexName, cExpression)<br>

**Alter Structure**<br>
ALTER("S", cTable, aStructure)<br>

**Drop Field**<br>
ALTER("D",cTable,cField)<br>

**Remove Index**<br>
ALTER("R",cTable,cIndex)<br>

<br>

### Remarks
The ALTER method allows you to perform the same action across all SQL engines without concern to syntax.<br>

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
	
	ALTER("T","addresses","address","V",50,0)<br>
	ALTER("P","addresses","name","nullok",false)<br>
	ALTER("I","addresses","name","upper(name)")<br>

### Notes

