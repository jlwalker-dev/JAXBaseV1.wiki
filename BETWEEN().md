BETWEEN(eTestValue, eLowValue, eHighValue)<br>


### Remarks
Tests whether eTestValue is between eLowValue and eHighValue, inclusive.  Returns a logical true (.T.) or false (.F.).<br><br>

### Parameters
**eTestValue**<br>
An expression representing the value to test.<br>

**eLowValue**<br>
The acceptable low end of the range to check.<br>

**eHighValue**<br>
The acceptable high end of the range to check.<br><br>

### Example
>`* Demonstrate BETWEEN() `<br>
>`CLEAR ALL`<br>
>`CLOSE ALL`<br>
>`SET CONSOLE ON`<br>
>`ACTIVATE CONSOLE`<br>
>`CLEAR`<br>
>
>`* Returns .T.`<br>
>`? BETWEEN(5,3,10)`<br>
>`? BETWEEN("C","A","Z")`<br>
>`? BETWEEN({01/15/2023},{10/01/2022},{5/16/2023 13:01:00})`<br>
>
>`* Returns .F.`<br>
>`? BETWEEN(5,6,10)`<br>
>`? BETWEEN("C","a","z")`<br>


### Return Value
Logical true (.T.) if the test succeeds, otherwise logical false (.F.)<br><br>

### Note
All values must be of the same data type.<br>

Dates and DateTimes can be intermingled as a DATE is actually stored as a DATETIME with the time portion set to 00:00:00.<br><br>

Only base types can be tested (numeric, logical, date, character, etc).  You cannot test objects.


### See Also
[[INLIST()]] Function<br>
[[MAX()]] Function<br>
[[MIN()]] Function<br>
