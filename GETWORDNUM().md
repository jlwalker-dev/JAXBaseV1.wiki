GETWORDNUM(cExpression, nIndex, cDelimiters)



Status
Slated for Version 0.6

Remarks
Returns the indicated word from a string of words.

Parameters
cExpression
Character expression containing the string to search.

nIndex
Numeric expression indicating which word to return'

cDelimiters
Character string containing the individual characters use as delimiters.

Example
* Demonstrate GETWORDNUM()
CLEAR ALL
CLOSE ALL
SET EXCLUSIVE ON
SET CONSOLE ON
ACTIVATE CONSOLE
CLEAR

lcString="Fourscore and seven years ago our fathers brought forth,"+CHR(13);
 	+"on this continent, a new nation, conceived in liberty, and"+CHR	(13);
+"dedicated to the proposition that all men are created equal."+CHR(13);
+"Now we are engaged in a great civil war, testing whether that"+CHR(13);
+"nation, or any nation so conceived, and so dedicated, can "+CHR(13);
+"long endure."

? GETWORDNUM(lcString,22)		&& Returns "the"


Return Value
Character

 
Note
The default delimiting characters are space, tab, carriage return, and line feed.

GETWORDNUM uses each character in cDelimiters separately to get the word count.

If one or more delimiting characters are grouped together, that group will be counted as one delimiter.

See Also
GETWORDCOUNT()
