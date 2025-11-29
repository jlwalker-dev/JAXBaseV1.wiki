AFONT(ArrayName [,cFontName])


Status
Slated for Version 0.6

Remarks
Places available font information into an array.

Parameters
ArrayName
Name of array to place the font information into.

cFontName
Specifies the name of the font for which information is placed into the array.

Example
* Demonstrate the AFONT() function
CLOSE ALL
CLEAR ALL

? AFONT(afInfo)

LIST MEMO LIKE afInfo


Note
Due to differences in Windows and Linux, the AFONT() function simply retrieves font information with name as the only filter.

If the cFontName parameter is not passed, all available font information is loaded to the array.

See Also
TXTWDITH() Function
