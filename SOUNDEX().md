SOUNDEX(cExpression)


Status
Slated for Version 0.6

Remarks
Returns a phonetic representation of the specified character expression.

Parameters
cExpression
Character expression to use in the soundex calculation.

Example
* Demonstrate 
CLEAR ALL
CLOSE ALL
SET CONSOLE ON
ACTIVATE CONSOLE
CLEAR

? SOUNDEX("JAXBase")
? SOUNDEX("Allen")


Return Value
Character

Note
The formula for creating a soundex representation is taken from https://physics.nist.gov/cuu/Reference/soundex.html

SOUNDEX() returns a four-character string and is not case sensitive.

See Also
DIFFERENCE() Function
