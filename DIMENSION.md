**DIMENSION ArrayName1[** nRows1 [,nColumns1] **]** [AS cType] [, **ArrayName2[** nRows1 [,nColumns1] **]** [As cType]...]<br>


### Remarks
Create one or more arrays with optional type protection.<br><br>

### Abbreviation
DIM<br><br>

### Parameters
**ArrayName1[nRows1 [, nColumns1]]**<br>
Numeric expressions that define how many rows and columns with which to initialize the array.<br>

**AS cType** - Slated for Version 1.0<br>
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

### Example

	* Demonstrate DIMENSION
	CLEAR ALL
	CLOSE ALL
	SET CONSOLE ON
	ACTIVATE CONSOLE
	CLEAR
	
	DIMENSION aArray1[2,2] AS Double, aArray2[2,2] AS DATE, aArray3[2,2]
	DISPLAY MEMORY LIKE aArray?


 
### Note
JAXBase departs from standard XBase with array definitions requiring subscripts to be surrounded by brackets (Example: Dimension aTest[40], bTest[10,2]).  JAXBase sees aTest[x] as an array and aTest(x) as a funciton call.  This requirement provides clarity to your code.<br>

All array elements are initialized to false(.F.) unless AS cType is used, in which case the empty value for that type is created.<br>

Arrays set AS cTYPE that receive compatible data types will convert as needed, otherwise an error will be generated.<br>

VarChar is that same as Character for memory variables in Version 1.<br>

<b>In Version 1:</b><br>
* All numeric types are converted and stored as double internally.
  * <b>I</b> type values outside the range -2,147,483,648 to 2,147,483,647 will cause an error.<br>
  * Version 2 will support the <b>Long</b> type.

An array that is not set AS cType can hold any data type in each array element.<br>

Arrays passed as parameters via DO / WITH are passed by reference unless they are part of an expression, or you are sending one element of the array, in which case that parameter is sent by value.<br><br>

### See Also
[[APARAMETERS]] Command<br>
[[LOCAL]] Command<br>
[[LPARAMETERS]] Command<br>
[[PRIVATE]] Command<br>
[[PARAMETERS]] Command<br>
[[PUBLIC]] Command<br>
