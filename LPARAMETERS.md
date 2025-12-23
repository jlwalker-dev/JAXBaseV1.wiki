LPARAMETERS var1 [As Type1][,var2 [As Type2]...<br>


### Remarks
Allows information to be received from a calling routine and places those values into the list of LOCAL variables.  If the calling routine sends fewer values than the LPARAMETERS statement allows, the remaining variables are set to .F. (false).   If the calling routine sends more values than are listed in the LPARAMETERS statement, an error is raised.<br><br>

### Abbreviation
LPAR<br>
LPARAMETER<br><br>

### Parameters
**var1, var2, var3...**<br>
Variable name to use in this routine <br>

**AS cType**<br>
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
>`* Demonstrate LPARAMETER`<br>
>`CLEAR ALL`<br>
>`CLOSE ALL`<br>
>`SET TALK OFF`<br>
>
>`DO TESTREF WITH 1,2,3`<br>
>`RETURN`<br>
>
>`PROCEDURE TESTREF`<br>
>`LPARAMETERS AA1, BB1, CC1`<br>
>`DO TESTLOCAL`<br>
>`RETURN`<br>
>
>`* Try to print out a variable from the TESTREF procedure`<br>
>`PROCEDURE TESTLOCAL`<br>
>`TRY`<br>
>`	? "BB1=",BB1`<br>
>`CATCH`<br>
>`	?? "BB1 is not available"`<br>
>`ENDTRY`<br>
>`RETURN`<br>

### Note
The LPARAMETERS statement creates the local variables from the list based on the information sent by the calling routine.  If a value, array or object is sent, the associated parameter variable becomes a copy of that value, array or object.  <br>

Passing by Reference may not be available before Version 1.0<br>

By default, DO/WITH passes objects and arrays by reference unless the object is part of an expression or a single array element is passed.  All other calls, such as a function call or object call, are passed by value.<br><br>

### See Also
[[APARAMETERS]] Command<br>
[[PARAMETERS]] Command<br>
[[DO/WITH]] Command<br>
[[JAXBase Field Types]]<br>
[[UDF Calls]]<br>
[[Object Calls]]<br>
