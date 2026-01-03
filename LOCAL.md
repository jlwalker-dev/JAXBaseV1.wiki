LOCAL var1 [AS cType] [,var2 [AS cType] [,var3  [AS cType]...]]<br>


### Remarks
The LOCAL command creates a local variable or array whose scope is the currently executing code module.  All variable elements are set to .F. upon initialization.<br><br>

### Parameters
**var1 [,var2 [,var3...]]**<br>
Variable list containing variables or array declarations.<br><br>

**AS cType**<br>
You may specify that all elements of an array to be of a type. The allowed data types are as follows.<br>

Code | Accepted | Compatible   Value Types
-- | -- | --
<b>B | B<br>Double<br>Doub | Double, Float, Integer, Numeric, Currency
<b>C | C<br>Character<br>Char<br>String<br>Str | Character, VarChar, VarBinary, Memo, General, or Blob
<b>D | D<br>Date<br>DT | Date or DateTime
<b>F | F<br>Float | Double, Float, Integer, Numeric, Currency
<b>I | I<br>Integer<br>Int | Double, Float, Integer, Numeric, Currency 
<b>L | L<br>Logical<br>Log<br>Bool<br>Boolean | Logical, numeric 1 (.T.) and 0 (.F.)
<b>N | N<br>Numeric<br>Number<br>Num | Double, Float, Integer, Numeric, Currency
<b>O | O<br>Object<br>Obj | Any JAXBase Class Object
<b>T | T<br>DateTime<br>DTTM | Date or DateTime
<b>V | V<br>VarChar<br>VarC | Character, VarChar, VarBinary, Memo, General, Blob
<b>Y | Y<br>Currency<br>Curr | Double, Float, Integer, Numeric, Currency
<b>Z | Z<br>ZTime | Date, DateTime

<br>

### Example

	LOCAL a,b,c[3]
	DISPLAY memory like *


### Note
JAXBase expects you to specify the exact variable name to create as a local variable and assigns the default value of False (.F.) in the current scope.<br>

You cannot declare an array (example: LOCAL aTest[4]) but you can declare a local variable and follow up with a dimension statement to create a local array variable.

If the variable is a private variable that was created in the current scope, an error will be raised.<br><br>

### See Also
[[PRIVATE]]<br>
[[PUBLIC]]<br>
