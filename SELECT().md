SELECT ([0|1|2|3|cTableAlias])

Remarks
Returns the number of the currently selected work area, the highest unused under 36768, the lowest unused workarea, the next highest unused workarea over 36767, or the workarea of the indicated alias name.

Parameters
0 – Returns the number of the current workarea
1 – Returns the number of the highest unused work area under 36768
2 – Returns the number of the lowest unused work area
3 – Returns the number of the next highest unused work area over 36767

cTableAlias – character expression of table alias to search

Example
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

Return Value
Numeric

Note
SELECT( ) returns the number of the current work and is the same as SELECT(0).
An uninitialized work area is activated when a SELECT command or SELECT() function references it.

See Also
ALIAS() Function
SELECT Command
