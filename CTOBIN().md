CTOBIN(cExpression [,cFlags])


Remarks
Converts a binary encoded number into a numeric value.

Parameters
cExpression
The character expression to convert.

cFlags
If the character expression is an 8 byte expression, you can control what is returned using the following:

cFlags is used to control what kind of value is returned where the first character is 1, 2, 4, or 8, indicating the type of value returned as shown in the table below.  The second character is I indicating integer, D for decimal, and U for unsigned integer.  An integer can be any length, but a Decimal is only 4 bytes (Float) or 8 bytes (Currency/Double).  The optional third character will be R indicating the original string is to be reversed before conversion.

If omitted, the result will be a signed integer representation ("4I").

If the original string is not 8 bytes in length, then cFlags is ignored.



1 | -127 to 127 or 0 to 255 if unsigned
-- | --
2 | -32,768 to 32,767 or 0 to 65,535 if unsigned
4 | Approximately 1.5 E - 45 to 3.4 E + 38 for a decimal   value   or   -2,147,486,648 to 2,187,483,647 for signed integer   or    0 to 4,294,967,296 for unsigned integer
8 | Approximately 2.2250738 E – 308 to 1.7976931 E + 308 for a decimal value<br>   or<br>-9,223,372,036,854,775,808 to 9,223,372,036,854,775,807 for signed integer<br>   or<br>0 to 18,446,744,073,709,551,615 for unsigned integer

Example
* Demonstrate CTOBIN()
CLEAR ALL
CLOSE ALL
SET EXCLUSIVE ON
SET CONSOLE ON
ACTIVATE CONSOLE
CLEAR

aStr=BINTOC(1024)
? CTOBIN(aStr)

aStr=BINTOC(8675309,"8I")
? CTOBIN(aStr,"4I")

aStr=BINTOC(10,"8D")
? CTOBIN(astr,"1I")



Return Value
Numeric

Note
If cExpression or cFlags have  invalid information, an error is generated.

See Also
BINTOC() Function
