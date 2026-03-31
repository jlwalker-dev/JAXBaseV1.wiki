The _InputMaskFillChar_ holds a character that is used to left fill areas of a mask.<br>

As an example, say you have a textbox where _InputMaskFillerChar="0" and _InputMaskSkip_ = .T. for an _InputMask_ = ""999.999.999":

When you enter the input area will look like "   .   .   ".  If you hit the 1 key, it will then become "1  .   .   ".  If you then hit the period and then a 2, the input area becomes "001.2  .  " and if you hit the period key again, the input area will look like "001.002.   ".<br>

<br>
If the _InputMaskFillerChar_ is blank, then performing the same scenario will cause the input area to look like:

* Before you hit a key:      "   .   .   "
* Hitting 1 and then period: "1  .   .   "
* Hitting 2 and then period: "1  .2  .   "

<br>

### Note
You should only use the _InputMaskFillChar__ property when there the masking characters are the same.  For instance, a datetime input mask, like "99/99/9999 : : :" will cause unpredictable results if you set _InputMaskFillChar_ to a non-empty value.

<br>

### See Also
[[Format]]<br>
[[InputMask]]<br>
[[InputMaskSkip]]<br>