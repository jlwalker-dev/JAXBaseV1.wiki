The _inputmask_ property allows you to set up what and how input will be placed into a control.<br>
  * A blank input mask allows input entry of any length to _MaxLength_.<br>
  * An input mask determines how many characters you can place into a control up to _MaxLength_.
  * An input mask determines what is allowed in each position.

Common Input Mask Characters

_**InputMask Characters**_<br>

Type | Description
 -- | -- 
 | **All Data**  
 | ! | Capitalize letters, but allow any other character
 | ^ | Capitalize letters, only allow letters
 | A | Letters only
 | 9 | Digits only
 | # | Any displayable ASCII character allowed
 | . | Decimal point.
 | , | Comma which can take the place of decimal for numeric or act as a thousand separator
 | - | Masking character for text, date, and datetime formats <br>like 999-99-9999, #-999, or 9999-99-99 99:99:99
 | / | Masking character for text, date, and datetime formats <br>like 9999/99/99 or 9999/99/99 99:99:99

<br>

Applies to [[TextBox]], [[Spinner]]<br>

<br>

### See Also
[[Format]]<br>
[[InputMaskSkip]]<br>
[[InputMaskFillChar]]<br>

