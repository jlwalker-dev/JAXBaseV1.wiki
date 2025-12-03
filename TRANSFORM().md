TRANSFORM(eExpression [,cFormat])<br>


### Remarks
Turns an expression into a formatted character string.<br><br>

### Parameters
**eExpression**<br>
Expression to convert (number, date, logical, etc).

**cFormat**<br>
Optional format string indicating how to format the value.<br><br>



cFormatCodes | Description
-- | --
@B | Left-justifies Numeric data within the display region.
@C | Appends a CR to positive Currency or Numeric values to indicate a credit.
@D | Converts Date and DateTime values to the current SET DATE format unless overriddend by including a date time format string.<br>Example: _@DYYYY-mm-DD_ will convert a date of 01/21/2001 to 2001-21-01.
@E | Converts Date and DateTime values to a BRITISH date format.
@L | Pads numeric data with leading zeroes.
@R | The transformation uses a format mask. The mask characters are not stored to the transformed value. Use only with character or numeric data. Mask characters include:   · 9 or #<br>  ! Converts lower-case letters to uppercase letters.<br>Note: JAXBase will not display mask characters that exceed the length of the converted expression.
@T | Trims leading and trailing spaces from character values.
@X | Appends DB to negative numeric values to indicate a debit.
@YL | Use Long Date system setting.
@YS | Use Short Date system setting.
@Z | If 0, converts currency or numeric values to spaces.
@( | Negative values are enclosed in parentheses.
@^ | Converts currency or numeric values to scientific notation.
@0 | Converts numeric or currency values to hexadecimal. The numeric value must be positive and  less than 4,294,967,296.
@! | Converts a character string to uppercase.
@$ | Adds the current currency symbol specified by SET CURRENCY to currency and numeric values. By default, the symbol is placed immediately before or after the value. However, the currency symbol and its placement (specified with SET CURRENCY), the separator character   (specified with SET SEPARATOR) and the decimal character (specified with SET POINT) can all be changed.
X | Specifies the width of character values. For example, if cFormatCodes is 'XX', 2 characters are returned.
Y | Converts logical True (.T.) and False (.F.) values to Y and N.
! | Converts a lowercase character to uppercase in the corresponding position in a character string.
. | Specifies the decimal point position in numeric values.
, | Separates digits to the left of the decimal point in numeric values.
9 | Specifies width of numeric values.    For example, if cFormatCodes is '999.99', the numeric   characters are formatted with three characters to the left of the decimal point, and two characters to the right.<br>Note: When specifying cFormatCodes for numeric values, the format code must be at least the size of the value you want to display.<br>If the format code is too small, you will receive asterisks in instead.

### Example

	* Demonstrate 
	CLEAR ALL
	CLOSE ALL
	SET EXCLUSIVE ON
	SET CONSOLE ON
	ACTIVATE CONSOLE
	CLEAR
	
	? TRANSFORM(4123.99,"99,999.99")
	? TRANSFORM(date(),"@D")


### Return Value
Character<br><br>

### Note
TRANSFORM converts expressions according as a VFP programmer would expect, while STRFORMAT converts expressions along the line of what a C# programmer would expect.<br>

If the value does not match the format string, an empty string is returned.<br><br>


### See Also
[[DTOC()]] Function<br>
[[TTOC()]] Function<br>
[[STRFORMAT()]] Function<br>
