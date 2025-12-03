SELECT ([0|1|2|3|cTableAlias])<br>

### Remarks
Returns the number of the currently selected work area, the highest unused under 36768, the lowest unused workarea, the next highest unused workarea over 36767, or the workarea of the indicated alias name.<br><br>

Parameters<br>
0 – Returns the number of the current workarea<br>
1 – Returns the number of the highest unused work area under 36768<br>
2 – Returns the number of the lowest unused work area<br>
3 – Returns the number of the next highest unused work area over 36767<br>

cTableAlias – character expression of table alias to search<br>

### Example

	* Demonstrate SELECT()
	CLEAR ALL
	CLOSE ALL
	SET COMPATIBLE OFF	&& Default value
	USE Company
	? “Test 1=”,SELECT(0)
	? “Test 2=”,SELECT(1)
	? “Test 3=”,SELECT(2)
	? “Test 4=”,SELECT(3)
	? “Test 5=”,SELECT(“Company”)
	? “Test 6=”,SELECT(“Customer”)

### Return Value
Numeric<br><br>

### Note
SELECT( ) returns the number of the current work and is the same as SELECT(0).<br>

An uninitialized work area is activated when a SELECT command or SELECT() function references it.<br><br>

### See Also
[[ALIAS()]] Function<br>
[[SELECT]] Command<br>
