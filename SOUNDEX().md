SOUNDEX(cExpression)<br>


### Remarks
Returns a phonetic representation of the specified character expression.<br><br>

### Parameters
**cExpression**<br>
Character expression to use in the soundex calculation.<br><br>

### Example

	* Demonstrate SOUNDEX()
	CLEAR ALL
	CLOSE ALL
	SET CONSOLE ON
	ACTIVATE CONSOLE
	CLEAR
	
	? SOUNDEX("JAXBase")
	? SOUNDEX("Allen")


### Return Value
Character<br><br>

### Note
The formula for creating a soundex representation is taken from https://physics.nist.gov/cuu/Reference/soundex.html<br>

SOUNDEX() returns a four-character string and is not case-sensitive.<br><br>

### See Also
[[DIFFERENCE()]] Function<br>
