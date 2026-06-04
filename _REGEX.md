Exposes the regular expression engine to JAXBase.<br>

Property | Data Type | Description
-- | -- | --
IgnoreCase | Logical | Directs Regex   methods to ignore case if true (.T.)
Pattern | Character | Optional   pattern to use for Regex calls
Text | Caracter | Optional text   to use for Regex calls

<br>The _REGEX object has the following methods.

Method | Description
-- | --
GetMatches | Returns an array of matches in the provided text, based on the Regex pattern.<br>GETMATCHES(ArrayName) Returns an array of matches in the Text property using the Patterns property.<br>GETMATCHES(ArrayName, cExpr) Returns an array of matches in cExpr using the Patterns property.<br>GETMATCHES(ArrayName. cText, cPattern)) Returns an array of matches in cText using patterns in cPattern
Replace | Returns a string of the text with replacements from a string based on the Regex pattern.<br> REPLACE(cReplace) Returns a string using Text with replacements of cReplace using the Patterns property.<br>REPLACE(cText, cPattern, cReplace) Returns a string using cText with replacements of cReplace using cPattern.
Split | Returns an array containing text being split based on the Regex pattern with optional case sensitivity criteria.<br>SPLIT(ArrayName) Return an array created using the Text property being split using the Pattern and IgnoreCase properties.<br>SPLIT(ArrayName, cText, cPattern) Return an array by splitting cText, using cPattern and IgnoreCase property.<br>SPLIT(ArrayName, cText, cPattern, lIgnoreCase) Return an array by splitting cText, using cPattern and lIgnoreCase parameters.

<br>

### Note
Pattern and Text properties can come in handy when you wish to perform several different actions using the same pattern or text.<br>

For more information, see [[Using the Regular Expression Object]]

<br>

### See Also
[[Environment Objects and Arrays]]
