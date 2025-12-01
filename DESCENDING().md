DECENDING([cIndexName | nIndexNumber [,nWorkArea | cAlias]])<br>


### Remarks
Returns a value of true (.T.) if the indicated index or compound index tag is ordered in descending order.<br><br>

### Parameters
**cIndexName**<br>
Character expression of an open index.  0 for the current selected index.<br>

**nIndexNumber**<br>
Numeric expression related to the list of open indexes.<br>

**nWorkArea**<br>
Numeric expression indicating the work area to check.<br>

**cTableAlias**<br>
Character expression indicating the alias of the table to check.<br>



### Return Value
Logical<br><br>

### Note
DESCENDING() returns a value of true (.T) under two conditions.  <br>
•	The selected index was created with the DESCENDING keyword and opened normally.<br>
•	The selected index with opened with the DESCENDING keyword in a USE, SET INDEX, or SET ORDER command.<br>

If you do not include any parameters, then DESCENDING() looks at the controlling index in the current work area.<br>

If there is no index currently selected, DESCENDING() returns a value of false (.F.).<br><br>

### See Also
[[INDEX]] Command<br>
[[SET INDEX]] Command<br>
[[SET ORDER]] Command<br>
[[USE]] Command<br>
