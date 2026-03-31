The _inputmask_ property allows you to set up what and how input will be placed into a control.<br>
  * A blank input mask allows input entry of any length to _MaxLength_.<br>
  * An input mask determines how many characters you can place into a control up to _MaxLength_.
  * An input mask determines what is allowed in each position.

Common Input Mask Characters

Character | Description
 -- | --
A | Letter only
\# | Any character
9 | Number, sign, period allowed
! | Uppercase letters but allows any character
^ | Uppercase letters only
. | Decimal or period
, | Thousands separator
/ | Date separator (99/99/9999)
- | Date separator (99-99-9999) and common separator (999-99-9999 or (999) 999-9999)
: | Time separator (99:99)

<br>

Applies to [[TextBox]], [[Spinner]]<br>

<br>

### See Also
[[Format]]<br>
[[InputMaskSkip]]<br>
[[InputMaskFillChar]]<br>

