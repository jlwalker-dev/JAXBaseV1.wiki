BINTOC(nExpression [, cFlags])<br>

### Remarks
Converts a numeric value to a binary character string.<br><br>

### Parameters
**nExpression**<br>
Numeric expression to convert.<br>

**cFlags**<br>
Expressed as a 1 to 3 byte string the first byte is 1, 2, 4, or 8, indicating the length of the character string returned.  The second character is I indicating integer, D for decimal, and U for unsigned integer.  An integer can be any length, but a Decimal is only 4 bytes (Float) or 8 bytes (Currency/Double).  The optional third character will be R indicating the string is to be reversed.<br>

If omitted, the result will be a 4 character, signed integer representation ("4I").  If the string is just a single character 1,2,4, or 8 then a signed integer value representation of nExprssion is returned.<br>

If the value is larger than the specified results, an error is raised.  The following table indicates expression ranges.<br>

Value | Range
-- | --
1 | -127 to 127 or 0 to 255 if unsigned
2 | -32,768 to 32,767 or 0 to 65,535 if unsigned
4 | Approximately 1.5 E - 45 to 3.4 E + 38 for a decimal   value<br>   or   <br>-2,147,486,648 to 2,187,483,647 for signed integer<br>   or    <br>0 to 4,294,967,296 for unsigned integer
8 | Approximately 2.2250738 E – 308 to 1.7976931 E + 308   for a decimal value<br>   or    <br>-9,223,372,036,854,775,808 to 9,223,372,036,854,775,807   for signed integer<br>   or   <br>0 to 18,446,744,073,709,551,615 for unsigned integer

<br>

### Example

	* Demonstrate BINTOC()
	CLEAR ALL
	CLOSE ALL
	SET CONSOLE ON
	ACTIVATE CONSOLE
	CLEAR
	
	? BINTOC(1,"1")
	? BINTOC(255,"1S")
	? BINTOC(124.06,"4F")
	? BINTOC(124.06,"8F")


### Return Value
Character<br><br>

### Note
When dealing with large numbers (4-byte Float, 8-byte Double, or Integers) you will lose precision when it returns scientific notation values.  <br>

JAXBase will attempt to protect integer values from scientific notation up to 72,057,594,037,927,936.<br>

JAXBase will attempt to protect precision of 8-byte decimal values in the range of -549,755,813,999.9999 to 549,755,813,999.9999 and outside that range it is subject to exponential notation and loss of information.  Greater precision to the right of the decimal point reduces the ultimate value before moving to scientific notation.<br>

All numbers are stored as double precision in JAXBase and converted as needed.  BINTOC() will cut off anything to the right of the decimal if saving as an integer type.<br>

Because of the way JAXBase stores internally and due to limits on four character conversion of numbers, it is best to convert an integer using BINTOC() as I8 if its value is over 8,388,608<br><br>


### See Also
[[CTOBIN()]] Function<br>
[[CREATEBINARY()]] Function<br>
[[Data Types]]<br>
