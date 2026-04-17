AFONT(ArrayName [,cFontName [,nFontSize | nFontCharSet [, nFlags]]])<br>


### Remarks
Places available font information into an array.<br><br>

### Parameters
**ArrayName**<br>
Name of array to place the font information into.<br>

**cFontName**<br>
Specifies the name of the font for which information is placed into the array.<br><br>

**nFontSize**<br>
Specifies a size for the font to look for.<br><br>

**nFontCharSet**<br>
Specifies a character set for the font.<br><br>

**nFontFlags**<br>
nFontFlag | Description
 -- | --
 0 | Third parameter is treated as a font size value.<br>If third parameter is -1, array is updated with all available font sizes for the font specified in cFontName for nonproportional fonts, such as MS Sans Serif, and AFONT( ) returns True (.T.). This behavior in Visual FoxPro 8.0 and later is equivalent to passing only the first two parameters.
1 | Third parameter is treated as a font character set. Array is populated with character sets available for the specified font.<br>If the third parameter passed is -1, array is updated with all available font character sets for the font specified in cFontName.



### Example
	
	* Demonstrate the AFONT() function
	? AFONT(afInfo)
	LIST MEMO LIKE afInfo


### Note
AFONT() returns .T. for success or .F. for an error or font not found.<br>

Due to differences in Windows and Linux, the AFONT() function simply retrieves font information with name as the only filter.<br>

If the cFontName parameter is not passed, all available font information is loaded to the array.<br>

### See Also
[[AFONTGLYPHS()]] Function<br>
[[AFONTINFO()]] Function<br>
[[TXTWDITH()]] Function<br>
Functions [[A through E]]<br>
Functions [[F through L]]<br>
Functions [[M through Y]]<br>
