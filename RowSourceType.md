### Remarks
RowSourceType is a numeric value that determines how a control is populated.

### ComboBox and ListBox
Value | Type | Description
 -- | -- | --
0 | None | No data source is used.  Items are added using AddItem or AddListItem methods.
1 | Value | Identical to RowSourceType=0 
2 | Alias |  **JAXBase is different from VFP**<br>You can only place a table or alias name into _RowSource_ and the first _ColumnCount_ fields are used.  If it's a comma delimited list, only the first parameter is used.
3 | SQL Statement | The _RowSource_ is a SQL Select statement
4 | Query | The _RowSource_ is a query file (QRP or JXQ extension)
5 | Array | An array name is placed into _RowSource_ an that array is used to populate the control.  If _ColumnCount_ is less than the number of columns in the array, only the first _ColumnCount_ columns are used.  If _ColumnCount_ is larger than the number of columns in the array, the entire array is used and the extra columns are set to an empty string.
6 | Fields | The rowsource contains a table or alias name with optional fields delimited by commas.
7 | Files | The _RowSource_ contains a file template (such as *.PRG) with an optional path<br>Example: C:\Temp\*.txt<br>If a path is not included, the default path is used.
8 | Table Structure | The _RowSource_ contains a table or alias name.  If none is provided, the currently open work area is used.
9 | Delimited String | **JAXBase is different from VFP**<br>A semicolon or comma-delimited list is used as the entries.
10 | Collection | _RowSource_ contains the name of a variable hold a collection

### Notes
***AddItem***, ***AddListItem***, ***RemoveItem***, and ***RemoveListItem*** methods are ignored unless _RowSourceType_ is 0 or 1.<br>

If _RowSourceType_=2 and _RowSource_=Alias.Field1,Field2,Field3... the Alias is stripped from the first entry of the comma-delimited string.<br>

In _RowSourceType_=4 and 6 require that the alias already be open.<br>

_RowSourceType_=6 and 8 work identical to VFP.<br>

_RowSourceType_=9 is new and a semicolon or comma-delmited list is used to populate the control.  Example: 1,2,3,4,5 is a list of numbers that will be converted to strings and placed into the control.<br>

Fields in _RowSourceType_ = 2,3,4,6 that are of type Memo, General, or Blob are ignored even if specifically listed in RowSource.<br>

All records marked for deletion are skipped.<br>





***

### Grid


### Notes


***

