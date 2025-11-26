DIMENSION ArrayName1(nRows1 [,nColumns1]) [AS cType] [,ArrayName2(nRows1 [,nColumns1])[As cType]...]<br>


### Remarks
Create one or more arrays with optional type protection.<br><br>

### Abbreviation
DIM<br><br>

### Parameters
**ArrayName1(nRows1 [, nColumns1])**<br>
Numeric expressions that define how many rows and columns with which to initialize the array.<br>

**AS cType** - Slated for Version 1.0<br>
You may specify that all elements of an array to be of a type. The allowed data types are as follows.<br>

Code | Full   Name | Compatible   Value Types
-- | -- | --
<b>B | Double | Double, Float, Integer, Numeric, Currency
<b>C | Character | Character, VarChar, VarBinary, Memo, General, or Blob
<b>D | Date | Date or DateTime
<b>F | Float | Double, Float, Integer, Numeric, Currency
<b>I | Integer | Double, Float, Integer, Numeric, Currency
<b>L | Logical | Logical, numeric 1 (.T.) and 0 (.F.)
<b>N | Numeric | Double, Float, Integer, Numeric, Currency
<b>O | Object | Any JAXBase Class Object
<b>T | DateTime | Date or DateTime
<b>V | VarChar | Character, VarChar, VarBinary, Memo, General, Blob
<b>Y | Currency | Double, Float, Integer, Numeric, Currency

### Example
>`* Demonstrate DIMENSION`<br>
>`CLEAR ALL`<br>
>`CLOSE ALL`<br>
>`SET CONSOLE ON`<br>
>`ACTIVATE CONSOLE`<br>
>`CLEAR`<br>

>`DIMENSION aArray1[2,2] AS Double, aArray2[2,2] AS DATE, aArray3[2,2]`<br>
>`DISPLAY MEMORY LIKE aArray?`<br>


 
### Note
All array elements are initialized to false(.F.) unless AS cType is used, in which case the empty value for that type is created.<br>

Arrays set AS cTYPE that receive compatible data types will convert as needed, otherwise an error will be generated.<br>

An array that is not set AS cType can hold any data type in each array element.<br>

Arrays passed as parameters via DO / WITH are passed by reference unless they are part of an expression or you are sending one element of the array, in which case that parameter is sent by value.<br><br>

### See Also
[[APARAMETERS]] Command<br>
[[LOCAL]] Command<br>
[[LPARAMETERS]] Command<br>
[[PRIVATE]] Command<br>
[[PARAMETERS]] Command<br>
[[PUBLIC]] Command<br>
