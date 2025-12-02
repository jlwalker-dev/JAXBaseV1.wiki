PIXELPOS(nTextPos, nPosType [, nText][, nGraphic])<br>


### Remarks
Using the screen's metrics, converts a text row or column position into a graphic position.

### Parameters
**nTextPos**<br>
Numeric expression for the text position.<br>

**nPosType**<br>
Numeric expression for the text position type (row, col)<br>

Value | Description
-- | --
1 | Returns the row conversion (default).
2 | Returns the column conversion.

**nText**<br>
If nText is omitted, it uses the full height or width of the screen in the conversion.  Inserting a value for nText allows you to calculate for specific source text display.<br><br>

**nGraphic**
If nGraphic is omitted, the value of the current graphic UI is used.  If a graphic UI is not in use, an error is generated if nGraphic is omitted.  Providing a value for nGraphic allows you to calculate for a specific target graphic display.<br><br>

### Example

	* Demonstrate PIXELPOS()
	CLEAR ALL
	CLOSE ALL
	SET EXCLUSIVE ON
	SET CONSOLE ON
	ACTIVATE CONSOLE
	CLEAR
	
	* Return the pixel row/col position coordinates
	* matching on-screen location for a 80 x 26 text
	* screen.
	? PIXELPOS(104,2,80,1024)
	? PIXELPOS(250,1,26,768)


### Return Value
Numeric<br><br>

### Note
During startup, JAXBase determines the number of rows each screen has when in text mode, along with the graphical resolution of each.  The PIXELPOS() function can be used to convert a text row or text column position into an equivalent pixel position so that objects written for text can be converted to the graphic UI.<br>

During the conversion, the pixel returned will match the starting position of the upper left pixel of the text block.<br>

Prior to Version 2.0, the utility of this functionality is limited in Windows and has basic support for Linux.  Version 2 will improve upon the capabilities of converting visual elements between text and graphic user interfaces.<br><br>

### See Also
[[TEXTPOS()]] Function<br>
