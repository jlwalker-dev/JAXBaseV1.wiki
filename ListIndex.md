_ListIndex_ can contain a value from 0 to the number of items in the ComboBox or ListBox control.<br>

A value of 0 means that nothing has been selected (the control will appear empty).

When the user selects an item from the dropdown list, _ListIndex_ is updated with it's position.   If the property is set to a value greater than 0, then the item in the list that is associated with that number will be displayed.<br>

### Example

	
	ocbo=createobject("combobox",[Name="cboFont";top=0;left=360;height=23;width=150;borderwidth=1])
	with ocbo
	    .AddItem("Courier New")
	    .AddiIem("Ariel")
	    .AddiIem("Times New Roman")
	    .ListIndex=1   && Display Courier New
	endwith

### See Also
[[ComboBox]]<br>
[[ListBox]]<br>
[[Class Reference]]
