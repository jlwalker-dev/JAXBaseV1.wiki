AFONTINFO(ArrayName [,cFontName])<br>


### Remarks
A highly improved version of the AFONT() function creating a 2D array with full font information.<br><br>

### Parameters
**ArrayName**<br>
Name of array to place the font information into.<br>

**cFontName**<br>
Optional parameter specifies the name match for which font information is placed into the array.<br><br>

### Example
	
	* Demonstrate the AFONTINFO() function
	? AFONTINFO(afInfo)
	
	LIST MEMO LIKE afInfo


### Note
AFONTINFO() returns the number of array rows in the specified array.<br>

<br>

### See Also
[[AFONT()]] Function<br>
[[AFONTGLYPHS()]] Function<br>
[[TXTWDITH()]] Function<br>
Functions [[A through E]]<br>
Functions [[F through L]]<br>
Functions [[M through Y]]<br>
