GETWORDCOUNT(cExpression [,cDelimiters])


Status
Slated for Version 0.6

Remarks
Counts the words in a string

Parameters
cExpression
Specifies the character expression whose words will be counted.

cDelimiters
The character expression that contains one or more delimiting characters.

Example
* Demonstrate GETWORDCOUNT()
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

? GETWORDCOUNT(lcString)	&& Returns 53


Return Value
Numeric

Note
The default delimiting characters are space, tab, carriage return, and line feed.

GETWORDCOUNT uses each character in cDelimiters separately to get the word count.

If one or more delimiting characters are grouped together, that group will be counted as one delimiter.

See Also
GETWORDNUM()
