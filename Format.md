The _Format_ property allows you to control what is allowed in a control.<br>
  * A blank Form allows input entry of any type of data, depending on _ControlSource_.<br>
  * Format determines can also determine various parameters of what is allowed.

_**Format Codes**_<br>
Code | Return Type | Description
 -- | -- | --
**Specifies type** | |
@D | Date      | Default mask is MM/dd/yyyy
@T | DateTime  | Default mask is MM/dd/yyyy HH:mm:ss (24 hour time)
@L | Logical   | Accepts only .T. or .F. as values and display
@B | Logical   | Accepts T,F as input and display
@Y | Logical   | Accepts Y,N as input and display
@N | Numeric   | Numeric input, including negative numbers with the default mask of 999999.99
@E | Character | Simple email validation
  | |
**Action Codes** | |
K | | Selects all text when control receives focus
! | Character | Captialize all letters regardless of input mask
P | Character | Proper case - first character of string and first character after each space are capitalized.
T | Character | Trim spaces
R | Character | When the data is text, the _Value_ property returns the contents minus mask characters (comma, underscore, dash, and $)
Z | Numeric or Character | If the value is a legal numeric value that resolves to 0, then replace the value with an empty string when focus is lost
<br>
<br>

### Notes
Format codes that do not relate to numeric values in a spinner control are ignored.<br>

<br>

Applies to [[TextBox]], [[Spinner]]<br>

<br>

### See Also
[[InputMask]]<br>
[[InputMaskSkip]]<br>
[[InputMaskFillChar]]<br>

