BETWEEN(eTestValue, eLowValue, eHighValue)


Remarks
Tests whether eTestValue is between eLowValue and eHighValue, inclusive.  Returns a logical true (.T.) or false (.F.).

Parameters
eTestValue
An expression representing the value to test.

eLowValue
The acceptable low end of the range to check.

eHighValue
The acceptable high end of the range to check.

Example
* Demonstrate 
CLEAR ALL
CLOSE ALL
SET CONSOLE ON
ACTIVATE CONSOLE
CLEAR

* Returns .T.
? BETWEEN(5,3,10)
? BETWEEN("C","A","Z")
? BETWEEN({01/15/2023},{10/01/2022},{5/16/2023 13:01:00})

* Returns .F.
? BETWEEN(5,6,10)
? BETWEEN("C","a","z")


Return Value
Logical true (.T.) if the test succeeds, otherwise logical false (.F.)

Note
All values must be of the same data type.
Dates and DateTimes can be intermingled as a DATE is actually stored as a DATETIME with the time portion set to 00:00:00.

See Also
INLIST() Function
MAX() Function
MIN() Function
