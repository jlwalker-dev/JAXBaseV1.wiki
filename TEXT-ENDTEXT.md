TEXT [to cVar [ADDITIVE] [TEXTMERGE] [NOSHOW] [PRETEXT eExpression]]<br>
&nbsp;&nbsp;&nbsp;&nbsp;Merge Text<br>
ENDTEXT<br>


### Status
Slated for Version 1.0<br><br><br>


### Remarks
Used to create custom text blocks for mail merging or commands to send to a SQL engine.<br><br>

### Parameters
**Merge Text**<br>
Text lines that are used to create the resulting text merge.<br>

**TO cVar**<br>
Character literal of variable name to store the resulting merged text.<br>

**ADDITIVE**<br>
If ADDITIVE is included, the resulting merged text is added to the contents of cVar, otherwise it is overwritten.<br>

**TEXTMERGE**<br>
The TEXTMERGE parameter causes the evaluation of merge fields in the merge text.<br>

**NOSHOW**<br>
By default, when the TEXT command is executed, the results are sent to the current output device (typically the console).  The NOSHOW parameter prevents that from happening.<br>

**PRETEXT eExpression**<br>
If eExpression is a character expression, insert it before each line of the results.<br>

If eExpression is a numerical expression, use the following table to understand its purpose.<br>

<b>Value (Additive) | <b>Description
-- | --
<b>1 | Eliminate spaces before each line
<b>2 | Eliminate tabs before each line
<b>4 | Eliminate carriage returns
<b>8 | Eliminate line feeds

### Example
>`* Demonstrate TEXT/ENDTEXT`<br>
>`CLEAR ALL`<br>
>`CLOSE ALL`<br>
>`SET CONSOLE ON`<br>
>`ACTIVATE CONSOLE`<br>
>`CLEAR`<br>
>
>`USE (_JAXFolder+"data\polldata")`<br>
>
>`TEXT TO cText TEXTMERGE NOSHOW`<br>
>`Dear <<Name>,`<br>
>
>`We have you listed as <<IsParty()>> and would like to remind you that`<br>
>`you live in voting precinct <<Precinct>>.  Your voting location is located`<br>
>`<<VotingLoc>>.`<br>
>
>`Thank you,`<br>
>
>`Jack B Nimble`<br>
>`Office of Voter Registration`<br>
>`ENDTEXT`<br>
>
>`? cText`<br>
>`USE`<br>
>`RETURN`<br>
>
>`PROCEDURE IsParty`<br>
>`RETURN ICASE(Party="R","Republican",Party="D","Democrat","Independent")`<br><br>

### Note
The text merge delimiters are set using the SET TEXTMERGE DELIMITERS command.<br>

When a textmerge field is evaluated, the results are trimmed of leading and trailing spaces.<br>

If a textmerge field cannot be evaluated, an error is generated.<br>

You have two ways of sending the results of the text command to a device.  <br>
• You can capture the results in a variable using the TO parameter and sending the value to a file, printer, or console. <br>
• You can direct console output to an alternate file or printer.<br>

While textmerge can be used to create letters, there are more modern methods discussed at Merging Text.<br>

### See Also
[[SET MEMOWIDTH]] Command<br>
[[SET TEXTMERGE]] Command<br>
[[SET TEXTMERGE DELIMITERS]] Command<br>
