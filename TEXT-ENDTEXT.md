TEXT [to cVar [ADDITIVE][TEXTMERGE][NOSHOW][PRETEXT eExpression]]
	Merge Text
ENDTEXT


Status
Slated for Version 1.0
Remarks


Parameters
Merge Text
Text lines that are used to create the resulting text merge.

TO cVar
Character literal of variable name to store the resulting merged text.

ADDITIVE
If ADDITIVE is included, the resulting merged text is added to the contents of cVar, otherwise it is overwritten.

TEXTMERGE
The TEXTMERGE parameter causes the evaluation of merge fields in the merge text.

NOSHOW
By default, when the TEXT command is executed, the results are sent to the current output device (typically the console).  The NOSHOW parameter prevents that from happening.

PRETEXT eExpression
If eExpression is a character expression, insert it before each line of the results.

If eExpression is a numerical expression, use the following table to understand its purpose.

Value   (Additive) | Description
-- | --
1 | Eliminate spaces before each line
2 | Eliminate tabs before each line
4 | Eliminate carriage returns
8 | Eliminate line feeds

Example
* Demonstrate
CLEAR ALL
CLOSE ALL
SET CONSOLE ON
ACTIVATE CONSOLE
CLEAR

USE (_JAXFolder+"data\polldata")

TEXT TO cText TEXTMERGE NOSHOW
Dear <<Name>,

We have you listed as <<IsParty()>> and would like to remind you that
you live in voting precinct <<Precinct>>.  Your voting location is located
<<VotingLoc>>.

Thank you,

Jack B Nimble
Office of Voter Registration
ENDTEXT

? cText
USE
RETURN

PROCEDURE IsParty
RETURN ICASE(Party="R","Republican",Party="D","Democrate","Independent")

Note
The text merge delimiters are set using the SET TEXTMERGE DELIMITERS command.

When a textmerge field is evaluated, the results are trimmed of leading and trailing spaces.

If a textmerge field cannot be evaluated, an error is generated.

You have two ways of sending the results of the text command to a device.  
•	You can capture the results in a variable using the TO parameter and sending the value to a file, printer, or console. 
•	You can direct console output to an alternate file or printer.

While textmerge can be used to create letters, there are more modern methods discussed at Merging Text.

See Also
SET MEMOWIDTH Command
SET TEXTMERGE Command
SET TEXTMERGE DELIMITERS Command
