AFONT(ArrayName [,cFontName])<br>


### Remarks
Places available font information into an array.<br><br>

### Parameters
**ArrayName**<br>
Name of array to place the font information into.<br>

**cFontName**<br>
Specifies the name of the font for which information is placed into the array.<br><br>

### Example
>`* Demonstrate the AFONT() function`<br>
>`CLOSE ALL`<br>
>`CLEAR ALL`<br>
>
>`? AFONT(afInfo)`<br>
>
>`LIST MEMO LIKE afInfo`<br>


### Note
Due to differences in Windows and Linux, the AFONT() function simply retrieves font information with name as the only filter.<br>

If the cFontName parameter is not passed, all available font information is loaded to the array.<br>

### See Also
[[TXTWDITH()]] Function<br>
