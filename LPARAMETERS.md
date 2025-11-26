LPARAMETERS var1 [As Type1][,var2 [As Type2]...<br>


### Remarks
Allows information to be received from a calling routine and places those values into the list of LOCAL variables.  If the calling routine sends fewer values than the LPARAMETERS statement allows, the remaining variables are set to .F. (false).   If the calling routine sends more values than are listed in the LPARAMETERS statement, an error is raised.<br><br>

### Abbreviation
LPAR<br>
LPARAMETER<br><br>

### Parameters
**Var**<br>
Variable name to use in this routine <br>

**As Type** (Slated for Version 1.0) <br>
Allows for strong typing and if the value passed is not of a compatible type or a value is later assigned that is not of a compatible type, an error is raised.  By Type only refers to JAXBase field types (B,C,D,F,I,L,N,T) and standard object classes.<br>

Values from General, Blob, Memo, JSON, VarChar (V) and Binary VarChar fields are considered Character (C) types.<br>

Date values can be sent to DateTime and the time value will be set to 00:00:00 while sending a DateTime value to a Date type will have the time value dropped.<br>

Any number type (B,F,I, or N) can be sent to any other number type with the appropriate conversion made if the value is not out of range (such as a Double value sent to an Integer that is outside the -2147483647 to 2147483647 range would raise an error).<br>

Using the EMPTY class will allow any object to be passed.  Attempting to send an array or other data type value to an object type will raise an error.<br>

The ARRAY type will accept any array.  If a field type value or object is sent, the results will be that value placed into an array, by value, with 1 element.  If an array is sent, it is passed by reference.<br><br>


 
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
