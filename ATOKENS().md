ATOKENS(ArrayName, cStringToSearch [, cLeftBound, cRightBound [,lIncludeBounds]])<br>


### Remarks
Returns a list of tokens that appear between two different bounding character strings.<br><br>

### Parameters
**ArrayName**<br>
Name of array to place the list of tokens.<br>

**cStringToSearch**<br>
Character based expression or field to search.  <br>

**cLeftBound**<br>
Character expression containing the left boundary. Default is "<<".<br>

**cRightBound**<br>
Character expression containing the right boundary. Default is ">>".<br>

**lIncludeBounds**<br>
Logical flag indicating whether to include the bounding strings in the results.  Default is true (.T.).<br>

### Example
>`* Demonstrate ATOKENS`<br>
>`CLEAR ALL`<br>
>`CLOSE ALL`<br>
>`SET CONSOLE ON`<br>
>`ACTIVATE CONSOLE`<br>
>`CLEAR`<br>
>
>`TEXT`<br>
>`Dear <<Name>>,`<br>
>
>`I sent you a bill for services rendered on <<Date1>> for an`<br>
>`Amount of <<Balance>> and have yet to receive payment.  It`<br>
>`Is now <<days>> days overdue.`<br>
>
>`Please bring your account up to date by <<Date2>>.`<br>
>
>`Thank you,`<br>
>
>`John Smith's Services`<br>
>`ENDTEXT`<br>
>
>`? ATOKENS(aToks)`<br>
>`DISPLAY MEMORY LIKE aToks`<br>
 
### Return Value
Numeric<br>

### Note
ATOKENS() returns the number of elements returned in the array.<br>

This command is helpful for creating your own mail merge logic as a preprocessor or complete replacement to the built in JAXBase features.<br>

If the array name does not exist, it will be created.  If the array name exists, it will be overwritten with the corresponding number of elements.  If there are no results, the array name is not created or modified.<br>

The character expressions cLeftBound and cRightBound can be any number of characters, but they must be different and ATOKENS() uses them as case-insensitive boundaries.<br>

cStringToSerch is unaffected by ATOKENS().<br>

### See Also
[[STREXTRACT()]] Function<br>
[[TEXT/ENDTEXT]] Command<br>
[[Merging Text in JAXBase]]<br>
