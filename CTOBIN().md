CTOBIN(cExpression [,cFlags])<br>


### Remarks
Converts a binary encoded number into a numeric value.<br><br>

### Parameters
**cExpression**<br>
The character expression to convert.<br>

**cFlags**<br>
If the character expression is an 8 byte expression, you can control what is returned using the following:<br>

cFlags is used to control what kind of value is returned where the first character is 1, 2, 4, or 8, indicating the type of value returned as shown in the table below.  The second character is I indicating integer, D for decimal, and U for unsigned integer.  An integer can be any length, but a Decimal is only 4 bytes (Float) or 8 bytes (Currency/Double).  The optional third character will be R indicating the original string is to be reversed before conversion.<br>

If omitted, the result will be a signed integer representation ("4I").<br>

If the original string is not 8 bytes in length, then cFlags is ignored.<br>


1 | -127 to 127 or 0 to 255 if unsigned
-- | --
2 | -32,768 to 32,767 or 0 to 65,535 if unsigned
4 | Approximately 1.5 E - 45 to 3.4 E + 38 for a decimal   value<br>   or   <br>-2,147,486,648 to 2,187,483,647 for signed integer<br>   or    <br>0 to 4,294,967,296 for unsigned integer
8 | Approximately 2.2250738 E – 308 to 1.7976931 E + 308 for a decimal value<br>   or<br>-9,223,372,036,854,775,808 to 9,223,372,036,854,775,807 for signed integer<br>   or<br>0 to 18,446,744,073,709,551,615 for unsigned integer

Example
>`* Demonstrate CTOBIN()`<br>
>`CLEAR ALL`<br>
>`CLOSE ALL`<br>
>`SET CONSOLE ON`<br>
>`ACTIVATE CONSOLE`<br>
>`CLEAR`<br>
>
>`aStr=BINTOC(1024)`<br>
>`? CTOBIN(aStr)`<br>
>
>`aStr=BINTOC(8675309,"8I")`<br>
>`? CTOBIN(aStr,"4I")`<br>
>
>`aStr=BINTOC(10,"8D")`<br>
>`? CTOBIN(astr,"1I")`<br>



### Return Value
Numeric<br>

### Note
If cExpression or cFlags have invalid information, an error is generated.<br><br>

All numbers are stored as double precision in JAXBase and converted as needed.  BINTOC() saves I4 as a four character single precision and I8 as an eight character double after removing anything to the right of the decimal.  CTOBIN() will convert 4 and 8 character strings to a double value internally, but set the decimals to 0 if the _cFlags_ starts with "I".<br>

Because of the way JAXBase stores internally and due to limits on four character conversion of numbers, it is best to convert an integer using BINTOC() as I8 if its value is over 8,388,608<br><br>

### See Also
[[BINTOC()]] Function<br>
