PRIVATE var1 [AS cType] [,var2 [AS cType] [,var3 [AS cType]...]]<br>


### Remarks
The PRIVATE command creates a variable or array whose scope is the currently executing code module and any code modules after that point.  All variable elements are set to .F. upon initialization<br><br>

### Parameters
**var1, var2, var3...**<br>
Variable list containing variables or array declarations.<br><br>

**AS cType** - Slated for Version 1.0<br>
You may specify that a variable or all elements of an array to be of a type. The allowed data types are as follows.<br>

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

<br>

### Example

	PRIVATE a,b,c[3]
	DISPLAY memory like *



### Note
Some xBase languages use the PRIVATE command as a flag setting and can have wildcards in the variable name so that if a matching variable is created, it is marked as local.  JAXBase expects you to specify the exact variable name and creates it if it is not already a variable in the current scope.<br>

You cannot declare an array (example: PRIVATE aTest[4]) but you can declare a private variable and follow up with a dimension statement to create a private array variable.<br>

If the variable was created in the current scope before being set private, an error will be thrown.<br>

### See Also
[[LOCAL]] Command<br>
[[PUBLIC]] Command<br>
