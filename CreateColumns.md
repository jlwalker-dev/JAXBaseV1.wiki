CREATECOLUMNS(cParameterString)<br>

<br>

### Remarks
The **CreateColumns** method provides a way to create the columns of a grid.  CreateColumns is destructive in that all columns of the grid are released and new ones are created based on the parameter string.<br>

### Parameters
**cParameterString**<br>
The parameter string is made up of comma delimited values separated by semicolons indicating the parameters for each column.  The parameters for each column are listed based on the following table.

Parameter | Description
 -- | --
1 | Caption
2 | [[Column Type]]
3 | Width
4 | Tool Tip Text

### Example
The following **CreateColumns** command will set up 4 columns of type CheckBox, TextBox, ComboBox, and TextBox.

	
	CREATECOLUMNS(["Active",1,30,"Is user active in the system";"User ID",0,150,"ID of User";"Department",3,120,"";"Email",0,250;"Email of user")
	

Creating a grid that will look similar to the following.

