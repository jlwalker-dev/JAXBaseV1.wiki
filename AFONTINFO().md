AFONTINFO(ArrayName [,cFontName])<br>


### Remarks
A highly improved version of the AFONT() function creating a 2D array with full font information.<br><br>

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
AFONTINFO() returns the number of array rows in the specified array.<br>

<br>

### See Also
[[TXTWDITH()]] Function<br>
