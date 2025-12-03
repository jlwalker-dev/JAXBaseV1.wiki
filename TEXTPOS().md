TEXTPOS(nPixelPos, nPosType [, nGraphic] [, nText])<br>

### Status
Basic support only, full support slated for Version 2.0<br><br>

### Remarks
Using the screen's metrics, converts a text row or column position into a graphic position.<br><br>

### Parameters
**nPixelPos**<br>
Numeric expression for the pixel position.<br>

**nPosType**<br>
Numeric expression for the text position type (row, col)<br>


Value | Description
-- | --
1 | Returns the row conversion (default).
2 | Returns the column conversion.

**nGraphic**<br>
If nGraphic is omitted, the value of the current graphic UI is used.  If a graphic UI is not in use, an error is generated if nGraphic is omitted.  Providing a value for nGraphic allows you to calculate for a specific target graphic display.<br>

**nText**
If nText is omitted, it uses the full height or width of the screen in the conversion.  Inserting a value for nText allows you to calculate for specific source text display.<br><br>

### Example

	* Demonstrate TEXTPOS()
	CLEAR ALL
	CLOSE ALL
	SET EXCLUSIVE ON
	SET CONSOLE ON
	ACTIVATE CONSOLE
	CLEAR
	
	* Return the text row/col position coordinates
	* matching on-screen location for a 1024x768
	* graphic area.
	? TEXTPOS(104,2,1024,80)
	? TESTPOS(250,1,768,26)



### Return Value
Numeric<br>

### Note
During startup, JAXBase determines the number of rows each screen has when in text mode, along with the graphical resolution of each.  The TEXTPOS() function can be used to convert a pixel position into an equivalent text row or text column position so that objects written for text can be converted to the TEXT only area.<br>

During the conversion, the text position returned will match the starting position of the upper left pixel of the text block rounded down.  A pixel position of 3 will return 0 for the text position.<br>

Prior to Version 2.0, the utility of this functionality is limited in Windows and has basic support for Linux.  Version 2 will improve upon the capabilities of converting visual elements between text and graphic user interfaces.<br><br>

### See Also
[[PIXELPOS()]] Function<br>
