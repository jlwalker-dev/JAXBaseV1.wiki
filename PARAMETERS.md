PARAMETERS var1 [AS cType] [,var2 [AS cType] [,var3 [AS cType]...]]<br>


### Remarks
Allows information to be received from a calling routine and places those values into the list of LOCAL variables.  If the calling routine sends fewer values than the PARAMETERS statement allows, the remaining variables are set to .F. (false).   If the calling routine sends more values than are listed in the PARAMETERS statement, an error is raised.<br><br>

### Abbreviation
PARA<br>
PARAMETER<br><br>

### Parameters
**Var**<br>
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

	* Demonstrate PARAMETERS and passing by value and reference
	CLEAR ALL
	CLOSE ALL
	SET TALK OFF
	PRIVATE A[2], B, C
	DO ResetVars
	
	* Passing A and C by reference
	DO TESTREF WITH A,B,C
	? "Test 1 Results"
	? REPLICATE("-",20)
	LIST MEMOMORY EXTENDED
	INKEY(5)
	
	* C is passed by value because it is an expression
	DO TESTREF WITH A,B,(C)
	? "Test 2 Results"`
	? REPLICATE("-",20)
	LIST MEMOMORY EXTENDED
	INKEY(5)`<br>
	
	* Only passed by value`<br>
	=TESTREF(A,B,C)
	? "Test 3 Results"
	? REPLICATE("-",20)
	LIST MEMOMORY EXTENDED
	INKEY(5)
	
	RETURN
	
	PROCEDURE TESTREF
	PARAMETERS AA1 AS ARRAY, BB1 AS N, CC1 AS EMPTY
	AA[1]=7
	BB1=3
	CC1.NAME="NewName"
	
	DO TESTLOCAL
	RETURN
	
	* Try to print out a variable from the TESTREF procedure
	PROCEDURE TESTLOCAL
	TRY
		? "BB1=",BB1
	CATCH
		?? "BB1 is not available"
	ENDTRY
	RETURN
	
	* Reset the variables for testing
	PROCEDURE ResetVars
	A[1]=1
	A[2]=2
	B=7.01
	C=CREATEOBJECT("FORM")
	RETURN


### Note
The PARAMETERS statement creates the private variables from the list based on the information sent by the calling routine.  If a value, array or object is sent, the associated parameter variable becomes a copy of that value, array or object.  <br>

Passing by Reference may not be available before Version 1.0<br>

By default, DO/WITH passes objects and arrays by reference unless the object is part of an expression or a single array element is passed.  All other calls, such as a function call or object call, are passed by value.<br><br>

### See Also
[[APARAMETERS]] Command<br>
[[DO/WITH]] Command<br>
[[JAXBase Field Types]]<br>
[[LPARAMETERS]] Command<br>
[[UDF Calls]]<br>
[[Object Calls]]<br>
