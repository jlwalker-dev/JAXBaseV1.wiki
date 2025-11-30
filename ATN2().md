ATN2(nYCoordinate, nXCoordinate)<br>


### Remarks
Returns the arc tangent in all four quadrants from specified values.<br>

### Parameters
**nYCoordinate**<br>
Numeric expression of the Y coordinate.<br>

**nXCoordinate**<br>
Numeric expression of the X coordinate.<br>

### Example
>`* Demonstrate ASCAN()`<br>
>`CLEAR ALL`<br>
>`CLOSE ALL`<br>
>`SET CONSOLE ON`<br>
>`ACTIVATE CONSOLE`<br>
>`CLEAR`<br>
>
>`? PI()			&& Displays 3.14`<br>
>`? ATN(0,-1)			&& Displays 3.14`<br>
>
>`gnX=COS(PI())`<br>
>`gnY=SIN(PI())`<br>
>
>`? ATN2(gnY,gnX)		&& Displays 3.14`<br>
>`? ATN2(gnY,gnX)/PI()		&& Displays 1`<br>


### Return Value
Numeric<br>

### Note
ATN2() returns the angle in radians between the line y=0 and the line connecting the given coordinates and the origin (0,0).  Use RTOD() to convert to degrees.<br>

ATN() returns a value between PI/2 and -PI/2. <br><br>

### See Also
[[ATAN()]] Function<br>
[[RTOD()]] Function<br>
[[SET DECIMALS]] Command<br>
[[TAN()]] Function<br>
