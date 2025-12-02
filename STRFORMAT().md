STRFORMAT(cExpression [, eExpression1 [, eExpression2 ...]])


Status
Slated for Version 1.0

Remarks
Merges values into a string formatted use specifier codes.

Parameters
cExpression
Character expression containing codes that indicate how to merge the eExpressions into the string.

eExpression1, eExpression2 …
Expressions that will be merged into cExpression.

Example
* Demonstrate 
CLEAR ALL
CLOSE ALL
SET CONSOLE ON
ACTIVATE CONSOLE
CLEAR

* The following returns "Dear John, you own me $12.43"
? STRFORMAT("Dear {0}, you owe me {0:c}","John",12.43)

? STRFORMAT("{0:0.000}",523.99437)	&& Returns "523.994"

* Returns "one for the money and 2 for the show"
? STRFORMAT("{%1} for the money and {%2} for the show","one",2)

? STRFORMAT("{0} + {0} = {1}",1,2)	&& Returns "1 + 1 = 2"

Return Value
Character

Note
STRFORMAT() uses codes like some popular languages where each {code} token accepts a value from the eExpression list.  If there are 7 {code} tokens in the string, 7 eExpressions are expected.  If there are not the right amount, an error is generated.

String format data {x} simply requires that you have the same number of eExpressions as the different {x} codes.  Thus, if you have {0}, {1}, and {2} but the first two are repeated several times, it only requires you to have three eExpressions to convert.
 
The following table shows various codes to use in the {} brackets.  

When you see x:, that stands for a number starting at zero and increasing with each {code} token.  Such as the following example: "{0:c}, {1:c}, {2}"

Number Formats

Code | Data   Type | Description
-- | -- | --
{x:c} |   |  
{x:e} |   |  
{x:f} |   |  
{x:g} |   |  
{x:n} |   |  

Custom Number Formats

Code | Data   Type | Description
-- | -- | --
{x:00.00} |   |  
{x:(0).##} |   |  
{x:0.000} |   |  
{x:0,0} |   |  
{x:0,0%} |   |  

Date and Time Formats

Code | Data   Type | Description
-- | -- | --
{x:d} |   |  
{x:D} |   |  
{x:t} |   |  
{x:T} |   |  
{x:f} or {x:F} |   |  
{x:g} or {x:G} |   |  
{x:M} |   |  
{x:r} |   |  
{x:s} |   |  
{x:u} |   |  
{x:U} |   |  
{x:Y} |   |  

String Format

Code | Data   Type | Description
-- | -- | --
{x} |   |  
{x,10} |   |  
{x,-10} |   |  

See Also
STR()
TOSTRING()
TRANSFORM()
