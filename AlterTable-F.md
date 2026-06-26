ALTER("F", cTable, cField, cType [, nLen [, nDec]])<b>

<br>

### Remarks
Alter a single field in a table.

<br>

### Parameters
**"F"**<br>
Flag indicating a field is to be added or updated.<br>

**cTable**<br>
Name of table to alter.<br>

**cField**<br>
Name of field to add or alter.<br>

**Type**<br>
JAXBase data type of field.<br>

cType | nLen | nDec | Data type  
 -- | -- | -- | --
B, Double | 8 | ? | Double 
C, Char, Character | ? | - | Character field of width n
D, Date | 8 | - | Date 
F, Float | ? | ? | Floating Numeric field of width n with d decimal places
G, General | 4 | - | General 
I, Integer | 4 | - | Integer 
L, Logical | 1 | - | Logical 
M, Memo | 4 | - | Memo 
N, Numeric | ? | ? | Numeric field of width n with d decimal places
Q, Varbinary | ? | - | Varbinary field of width n
T, DateTime | 8 | - | DateTime 
V, Varchar | ? | - | Varchar field of width n
W, Blob | 4 | - | Blob 
Y, Currency | 8 | 4 | Currency 
 
Field types B,D,G,I,L,M,T,W, and Y have fixed field lengths and any value give for nLen is ignored.  Conversely, field types D,G,I,L,M,Q,T,V,W,Y have fixed nDec precision values and any value given in nDec is ignored.<br>

**nLen**<br>
Optional Length of field.<br>

**nDec**<br>
Optional number of decimals the field will support.<br>

<br>

### Notes
This command will only allow you to add a field that does not exist or change the data type, length, and decimal precision of a field that does exist.<br>


<br>

### See Also
[[AlterTable]]<br>
[[AlterTable P]]<br>
[[AlterTable S]]<br>
[[AlterTable I]]<br>
[[AlterTable D]]<br>
[[AlterTable R]]<br>
<br>
[[SQL]] class<br>
