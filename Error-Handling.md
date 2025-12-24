Error handling is quite different in JAXBase as the ON ERROR command was removed from the system.  This was done to force developers to be more structured in their error handling.  The TRY/CATCH structure should be used in code while classes have an ERROR event and new AERROR array.<br>


### AError Array and the ERROR Method
Most classes have the new AError array with each element containing an object like the object created by the CATCH TO statement.  Each element holds the following properties.<br>

<b>Property | <b>Data Type | <b>Description
-- | -- | --
<b><i>ErrorNo | Numeric | The current error code - 0 means no error.
<b><i>LineNo | Numeric* | The line number where the error occurred.
<b><i>Message | Character* | The error message returned by the class.
<b><i>Procedure | Character* | The procedure where the error occurred.

* When reset to its blank state, the LineNo, Message, and Procedure properties are set to False (.F.)<br>

When a class method or event is executed, the AError array is reset to its blank state which has a single row and ErrorNo is zero (0).  When control is returned from the class, checking the AError[1].ErrorNo value will tell you if an error occurred by checking if the value is greater than zero.  It's important to note that if a class property is set outside of the class, such as in the following example, an error is thrown in JAXBase.

	* Program: Test.prg
	try
		aa=CREATEOBJECT("FORM")
		aa.Caption=1  && causes the CATCH to execute
	catch to loerr
		? loerr.ErrorNo  && error 11
		? aa.AError[1,1] && error 11
	endtry


When the ERROR event in a class is left blank, errors in class execution are silently recorded to the AError array for post-mortem use.  When the execution returns to your code, you have the option to interrogate the AError array to see if any errors occurred.  Adding code to the ERROR event will allow you to catch and manage errors, giving you opportunities to correct and retry the action.<br>

Here is an example of using the AError array to check for errors post-mortem.<br>

>`* CREATE THE SQL OBJECT`<br>
>`MyDB=CREATEOBJECT("sql")`<br>
>
>`* Just fill in the connection data`<br>
>`WITH MyDB`<br>
>`	.Driver="SQL Server"`<br>
>`	.Server="MyServer"`<br>
>`	.Port=1433	&& Default SQL Server connection`<br>
>`	.USERID="sqladmin"`<br>
>`	.PASSWORD="BobIsAtHD-3167"`<br>
>`	.DATABASE="JAXCorp"`<br>
>`	.CONNECT	&& Try to connect`<br>
>`ENDWITH`<br>
>
>`* Look at the AError array`<br>
>`DO CASE`<br>
>`	CASE MyDB.AError[0].ErrorNo=0		&& No errors!`<br>
>`	CASE MyDB.AError[0].ErrorNo=6000	&& Invalid Connection String`<br>
>`	CASE MyDB.AError[0].ErrorNo=6002	&& Not authorized`<br>
>`	OTHERWISE`<br>
>`ENDCASE`<br>

 
### TRY/CATCH
While it is possible to put a single TRY/CATCH structure in the main procedure to catch all errors in your program, this is less than optimal.  Errors, when they happen, should be caught and dealt with as soon as possible to create a more secure and polished application.  

Ideally, your code would be written in a way to eliminate most run-time errors.  However, it is difficult to prevent errors caused by external forces (think user input, corrupted data, file and network issues).  Planning and preparing for error events will help prevent spending hours on the phone with frustrated users.

While it takes time to plan and write proper error catching and handling routines, the time savings will easily repay that effort once your application is in the hands of hundreds or even thousands of users.

JAXBase makes every effort to correctly identify errors and the chapter JAXBase: Error Codes will be invaluable for helping identify them.  Ideally, your TRY/CATCH routine will look for and handle common errors and allow users to correct and retry the action to move forward.   However, that is not always possible, so you should allow for the ability to gracefully exit the subroutine and go back to a spot that will allow them to continue to either correct the issue, or work on other tasks while someone looks at the problem.

### CATCH / WHEN
Having the ability to write code for a specific error event can improve the performance and security of your system.  While you may not need to be overly detailed in every instance, taking advantage of where it will help the user will improve the usability of your system.

The CATCH / WHEN clause allows you to create a code block that is only run when a specific error occurs in your code.  This not only gives you greater flexibly, it also makes it easier to maintain your code, since you will have different actions occurring in separate code blocks.

The next section provides an example of a simplified, yet real life example of a form that reads in data, like an excel spreadsheet or formatted flat file.  The user selects the file to process in the code block attempts to load the data to a temporary table or cursor and checks the validity of the data.  Having separate CATCH/WHEN statements makes it easier to create and maintain the various issues that are easily anticipated, leaving the last CATCH statement to deal with unexpected issues, which may simply be where the user abandons the task and makes a phone call to someone about the issue.

 
### TRY/CATCH/WHEN Example
A well-designed TRY/CATCH structure will have the ability to handle numerous types of errors and provide the ability to recover from as many as possible.  

>`* The user selects a file which is loaded into a temporary `<br>
>`* table for further processing.  `<br>
>`DO WHILE .T.`<br>
>`	TRY`<br>
>`		<program code>`<br>
>`	CATCH TO loErr WHEN loErr.ErrorNo=1	&& File not found`<br>
>`		ans=MESSAGEBOX("File "+filename+" not found."+chr(13)+;`<br>
>`			"Would you like to try selecting a different one?",4)`<br>
>
>`		IF ans=6`<br>
>`			CONTINUE	&& Loop around`<br>
>`		ENDIF`<br>
>
>`	CATCH TO loErr WHEN loErr.ErrorNo=3	&& File in use`<br>
>`		ans=MESSAGEBOX("File "+filename+" is in use."+chr(13)+;`<br>
>`		"Would you like to make another attempt?",4)`<br>
>`
>`		IF ans=6`<br>
>`			CONTINUE	&& Loop around`<br>
>`		ENDIF`<br>
>
>`	CATCH TO loErr WHEN loErr.ErrorNo=4	&& End of file encountered`<br>
>`		<code to log the error>`<br>
>`		ans=MESSAGEBOX("The file ended unexpectedly and may be corrupted."+chr(13)+;`<br>
>`		"Would you like to use what you have?"+chr(13);`<br>
>`		"(Selecting NO will throw away what was loaded.)",4)`<br>
>
>`		IF ans=7`<br>
>`			<program code to clear loaded data>`<br>
>`			CONTINUE	&& Allow them to try a different file`<br>
>`		ENDIF`<br>
>
>`	CATCH TO loErr	&& Catch-all for unhandled events`<br>
>`		<code to log the error>`<br>
>`		ans=MESSAGEBOX("An unexpected error occurred and data"+chr(13)+;`<br>
>`		"may be corrupted.  The error has been logged."+chr(13)+;`<br>
>`		"Whould you like to try another file?",4)`<br>
>
>`		<code to clear data file>`<br>
>
>`		IF ans=6`<br>
>`			CONTINUE	&& Loop around to try another file`<br>
>`		ENDIF`<br>
>`	FINALLY`<br>
>`		EXIT`<br>
>`	ENDTRY`<br>
>`ENDDO`<br>
>
>`* If the temporary table was not created or is empty, then nothing`<br>
>`* will be processed and control is returned to the menu.`<br>
>`<program code>`<br>

In the above example, there is different logic to handle each anticipated type of error along with a general catch-all to deal with unanticipated problems.  In each, the user has a choice to try again, or unload the data and continue, where the program will simply skip any further steps as there is no data to process.

### See Also
[[TRY/CATCH/FINALLY/ENDTRY]] Command<br>
[[Error method]]<br>
[[Errors List]]<br>