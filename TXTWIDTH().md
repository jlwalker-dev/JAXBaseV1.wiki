TXTWIDTH(cExpression, cFont, nSize [, cStyle]])


Status
Slated for Version 0.6

Remarks
Returns the width of a string in pixels based on the current or specified font information.

Parameters
cExpression
Expression containing the character string to measure.

cFont
Required character expression holding the name of the font to use.  The font name will match the first available font in a case-insensitive search.  In Windows, "COURIER" will usually match "Courier New" while in Linux it will usually match "Courier".

nSize
Required numeric expression indicating font size.

cStyle
Optional character expression indicating font styles. Omitted or empty string means normal style.

Character | Font   Style
-- | --
B | Bold
I | Italic
O | Outline
Q | Opaque
S | Shadow
- | Strikeout
T | Transparent
U | Underline

Example
* Demonstrate 
CLEAR ALL
CLOSE ALL
SET CONSOLE ON
ACTIVATE CONSOLE
CLEAR

? TXTWIDTH("hello!", "Courier", 10)



Return Value
Numeric

Note
If the font and size combination is not available, TXTWIDTH will return 0.


See Also
GETFONT() Function
LEN() Function
