ALINES(ArrayName, cExpression [, nFlags][, cParseChar1 [, cParseChar2 [, ...]]])<br>


### Remarks
Copies lines in a character expression or memo field into an array.<br><br>

### Parameters
**ArrayName**<br>
Name of the array to create that holds the individual lines parsed from cExpression.  <br>

**cExpression**<br>
The character expression or field to parse.<br>

**nFlags**<br>
Numeric expression alters how the ALINES() function works and are described by the following table.<br>

Bit | Additive Value | Description
-- | -- | --
0 | 1 | (Default) Removes leading and trailing spaces and any   trailing zeros (0), parse is case-sensitive, all elements are included, even   if empty, does not include the parse characters in the results, does not   include the last line if empty.
1 | 2 | Include the last element in the array even if it is   empty.
2 | 4 | Do not include empty elements.
3 | 8 | Specifies case-insensitive parse character searches.
4 | 16 | Include the parsing characters in the results.

**[, cParseChar1 [, cParseChar2 [, …]]]**<br>
Specifies one or more parse characters used to break the data into separate lines.  If no parse characters are included, then CHR(13) is the default.<br>


 
### Example
>`* A simple demonstration of ALINES()`<br>
>`SET CONSOLE ON	&& Open the default console window`<br>
>`ACTIVATE CONSOLE	&& Activate the default console window`<br>
>`CLEAR ALL
>`CLEAR
>`lcString="Fourscore and seven years ago our fathers brought forth,"+CHR(13);`<br>
>` 	+"on this continent, a new nation, conceived in liberty, and"+CHR(13);`<br>
>`+"dedicated to the proposition that all men are created equal."+CHR(13);`<br>
>`+"Now we are engaged in a great civil war, testing whether that"+CHR(13);`<br>
>`+"nation, or any nation so conceived, and so dedicated, can "+CHR(13);`<br>
>`+"long endure."`<br>
>
>`? ALINES(aGettysburg1,lcString)			&& Displays 6`<br>
>
>`? ALINES(aGettysburg2,lcString,0,',','.')	&& Displays 10`<br>
>
>`SET ALTERNATE TO GETTY.TXT`<br>
>`SET ALTERNATE ON`<br>
>`LIST MEMORY LIKE aGettysburg1`<br>
>`?
>`?
>`LIST MEMORY LIKE aGettysburg2`<br>
>`SET ALTERNATE OFF`<br>
>`SET ALTERNATE TO`<br>


### Returns
Numeric<br>

### Note
If the array name does not exist, it will be created.  If it does exist, it will be overwritten and given the corresponding number of elements.<br>

In Windows, most text files terminate lines with the CHR(10)+CHR(13) character pair.  If you do not want to include the CHR(10) in the results, you should use the TRANCHAR() command to first remove the unwanted characters.<br><br>

### See Also
[[MEMLINES()]] Function<br>
[[ATLINE()]] Function<br>
[[CHRTRAN()]] Function<br>
[[SET ALTERNATE]] Command<br>
[[SET MEMOWIDTH]] Command<br>
[[STRTRAN()]] Function<br>
[[How JAXBase Deals with Arrays]]<br>
