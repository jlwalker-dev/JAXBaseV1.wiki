CTOD(cExpression)<br>


### Remarks
Convert a character date expression to a Date data type.<br><br>

### Parameters
**cExpression**<br>
Character expression in a recognized Date format.  See How JAXBase Handles Dates.<br><br>

### Example
>`* Demonstrate CTOD()`<br>
>`CLEAR ALL`<br>
>`CLOSE ALL`<br>
>`SET CONSOLE ON`<br>
>`SET STRICTDATE TO 0`<br>
>`ACTIVATE CONSOLE`<br>
>`CLEAR`<br>
>
>`cDate="09/05/2025"`<br>
>`? CTOD(cDate)`<br>
>`? CMONTH(CTOD(cDate))`<br>
>`? CTOD("09-05-2025")`<br>
>`? CTOD("2025-09-05")`<br>
>
>`SET DATE TO BRITISH`<br>
>`? CMONTH(CTOD("05-09-2025"))`<br>


### Return Value
Date<br><br>

### Note
If an invalid date expression is encountered, a blank date value {  /  /    } is returned.<br><br>

### See Also
[[DATE()]] Function<br>
[[DATETIME()]] Function<br>
[[CMONTH()]] Function<br>
[[SET DATE]] Command<br>
[[SET STRICTDATE]] Command<br>
