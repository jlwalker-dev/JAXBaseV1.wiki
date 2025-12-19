TRY<br>
&nbsp;&nbsp;&nbsp;&nbsp;Command block<br>
CATCH [TO cErrObj] [ WHEN lExpression ]<br>
&nbsp;&nbsp;&nbsp;&nbsp;Command block<br>
FINALLY<br>
&nbsp;&nbsp;&nbsp;&nbsp;Command block<br>
ENDTRY<br>


### Status
Slated for Version 0.8<br><br>

### Remarks
Creates a structured error handling system to catch and process errors for a block of code.<br><br>

### Parameters
**TRY**<br>
Beginning of the TRY/CATCH/FINALLY/ENDTRY structure.<br>

**CATCH**<br>
Beginning of the CATCH block which is executed when an error occurs in the command block following the TRY statement.<br>

**TO cErrObj**<br>
Creates an object variable named after the character literal name that contains the following properties.<br>

<b>Property | <b>Data   Type | <b>Description
-- | -- | --
<b>ErrorNo | Numeric | Error number
<b>LineNo | Numeric | Line where error occurred
<b>Message | Character | Error Message
<b>Procedure | Character | Procedure where error occurred (may be catching an   error from a UDF)
<b>StackLevel | Numeric | Program level where error occurred.  Especially used when performing recursion.

<br>

**WHEN lExpression**<br>
The WHEN clause allows you to have several CATCH statements, each of which will handle different error conditions.  <br>

**FINALLY**<br>
Start of finally block which is usually cleanup code to close resources opened in the TRY block.<br>

**ENDTRY**<br>
End of TRY/CATCH/FINALLY/ENDTRY structure.<br>

 
### Example
>`* Demonstrate`<br>
>`CLEAR ALL`<br>
>`CLOSE ALL`<br>
>`SET CONSOLE ON`<br>
>`ACTIVATE CONSOLE`<br>
>`CLEAR`<br>
>
>`TRY`<br>
>`	FOR i = 3 to -1`<br>
>`		DO TEST1 WITH i`<br>
>`	ENDFOR`<br>
>`CATCH TO loErr`<br>
>`	? "Error",TRANSFORM(loErr.ErrorNo)"@ line",TRANSFORM(loErr.LineNo),"in",loErr.Procedure`<br>
>`ENDCATCH`<br>
>`RETURN`<br>

>`* Will thrown an error when passed -1`<br>
>`PROCEDURE TEST1`<br>
>`PARAMETERS tnIdx`<br>
>`? SUBSTR("ABCDEFG",tnIdx,1)`<br>
>`RETURN`<br>


### Note
The CATCH block only executes if an error occurs which is passed to the CATCH command.<br>

The FINALLY code block only executes if the TRY or CATCH block successfully executes and a QUIT or CANCEL command is not executed in either command block.<br>

If an error occurs in the CATCH block, an error is generated that needs to be caught TRY/CATCH/FINALLY/ENDTRY in the CATCH block, an ON ERROR command, or an Error event.  Failing that, the program will terminate.<br>

A program, UDF, or method/event that was called from the TRY/CATCH/FINALLY/ENDTRY structure that generates an error and does not have its own error handler, sends the error to the CATCH block.<br>

The WHEN clause can access the cErrObj created in the TO clause.  During an error, each clause is evaluated and the first catch statement evaluating to True (.T.) is executed.  If you use one or more CATCH WHEN statements, then there should be just a CATCH after to catch any unhandled error conditions.<br>


### See Also
[[ON ERROR]] Command<br>
[[Error Handling]]<br>
[[Errors List]]<br>
