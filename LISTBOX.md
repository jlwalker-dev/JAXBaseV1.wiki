### Remarks

### Properties

### Methods

**Notes**
AddItem and AddListItem are identical in use.  If a value is sent, it is converted to character data and added to the list.  If an array is sent, the values in the first column are converted to character data before being added to the list.<br>

RemoveItem and RemoveListItem are identical in use.  Typically, a string value is sent that matches an item to be removed.  However, if a numeric value is sent, whether as a value or as an element in the first column of an array, and it is within the range of 1 to the number of list items, then the list item at that position is removed.  Otherwise, the numeric value is converted into a string and an attempt is made to find and remove a matching item.<br><br>

### Events

### See Also
[[Class Reference]]<br>