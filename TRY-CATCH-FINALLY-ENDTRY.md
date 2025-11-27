TRY
	Command block
CATCH [TO cErrObj] [ WHEN lExpression ]
	Command block
FINALLY
	Command block
ENDTRY


Status
Slated for Version 0.8

Remarks
Creates a structured error handling system to catch and process errors for a block of code.

Parameters
TRY
Beginning of the TRY/CATCH/FINALLY/ENDTRY structure.

CATCH
Beginning of the CATCH block which is executed when an error occurs in the command block following the TRY statement.

TO cErrObj
Creates an object variable named after the character literal name that contains the following properties.

Property | Data   Type | Description
-- | -- | --
ErrorNo | Numeric | Error number
LineNo | Numeric | Line where error occurred
Message | Character | Error Message
Procedure | Character | Procedure where error occurred (may be catching an   error from a UDF)
StackLevel | Numeric | Program level where error occurred.  Especially used when performing recursion.

WHEN lExpression
The WHEN clause allows you to have several CATCH statements, each of which will handle different error conditions.  

FINALLY
Start of finally block which is usually cleanup code to close resources opened in the TRY block.

ENDTRY
End of TRY/CATCH/FINALLY/ENDTRY structure.

 
Example
* Demonstrate
CLEAR ALL
CLOSE ALL
SET CONSOLE ON
ACTIVATE CONSOLE
CLEAR

TRY
	FOR i = 3 to -1
		DO TEST1 WITH i
	ENDFOR
CATCH TO loErr
	? "Error",TRANSFORM(loErr.ErrorNo)"@ line",TRANSFORM(loErr.LineNo),"in",loErr.Procedure
ENDCATCH
RETURN

* Will thrown an error when passed -1
PROCEDURE TEST1
PARAMETERS tnIdx
? SUBSTR("ABCDEFG",tnIdx,1)
RETURN


Note
The CATCH block only executes if an error occurs which is passed to the CATCH command.

The FINALLY code block only executes if the TRY or CATCH block successfully executes and a QUIT or CANCEL command is not executed in either command block.

If an error occurs in the CATCH block, an error is generated that needs to be caught TRY/CATCH/FINALLY/ENDTRY in the CATCH block, an ON ERROR command, or an Error event.  Failing that, the program will terminate.

A program, UDF, or method/event that was called from the TRY/CATCH/FINALLY/ENDTRY structure that generates an error and does not have its own error handler, sends the error to the CATCH block.

The WHEN clause can access the cErrObj created in the TO clause.  During an error, each clause is evaluated and the first catch statement evaluating to True (.T.) is executed.  If you use one or more CATCH WHEN statements, then there should be just a CATCH after to catch any unhandled error conditions.


See Also
ON ERROR Command
Error Handling
