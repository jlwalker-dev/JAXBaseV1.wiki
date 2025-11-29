ALINES(ArrayName, cExpression [, nFlags][, cParseChar1 [, cParseChar2 [, ...]]])


Remarks
Copies lines in a character expression or memo field into an array.

Parameters
ArrayName
Name of the array to create that holds the individual lines parsed from cExpression.  

cExpression
The character expression or field to parse.

nFlags
Numeric expression alters how the ALINES() function works and are described by the following table.

Bit | Additive Value | Description
-- | -- | --
0 | 1 | (Default) Removes leading and trailing spaces and any   trailing zeros (0), parse is case-sensitive, all elements are included, even   if empty, does not include the parse characters in the results, does not   include the last line if empty.
1 | 2 | Include the last element in the array even if it is   empty.
2 | 4 | Do not include empty elements.
3 | 8 | Specifies case-insensitive parse character searches.
4 | 16 | Include the parsing characters in the results.

[, cParseChar1 [, cParseChar2 [, …]]]
Specifies one or more parse characters used to break the data into separate lines.  If no parse characters are included, then CHR(13) is the default.


 
Example
* A simple demonstration of ALINES()
SET CONSOLE ON	&& Open the default console window
ACTIVATE CONSOLE	&& Activate the default console window
CLEAR ALL
CLEAR
lcString="Fourscore and seven years ago our fathers brought forth,"+CHR(13);
 	+"on this continent, a new nation, conceived in liberty, and"+CHR	(13);
+"dedicated to the proposition that all men are created equal."+CHR(13);
+"Now we are engaged in a great civil war, testing whether that"+CHR(13);
+"nation, or any nation so conceived, and so dedicated, can "+CHR(13);
+"long endure."

? ALINES(aGettysburg1,lcString)			&& Displays 6

? ALINES(aGettysburg2,lcString,0,',','.')	&& Displays 10

SET ALTERNATE TO GETTY.TXT
SET ALTERNATE ON
LIST MEMORY LIKE aGettysburg1
?
?
LIST MEMORY LIKE aGettysburg2
SET ALTERNATE OFF
SET ALTERNATE TO


Returns
Numeric

Note
If the array name does not exist, it will be created.  If it does exist, it will be overwritten and given the corresponding number of elements.

In Windows, most text files terminate lines with the CHR(10)+CHR(13) character pair.  If you do not want to include the CHR(10) in the results, you should use the TRANCHAR() command to first remove the unwanted characters.

See Also
MEMLINES( ) Function
ATLINE( ) Function
CHRTRAN() Function
SET ALTERNATE Command
SET MEMOWIDTH Command
STRTRAN() Function
How JAXBase Deals with Arrays
