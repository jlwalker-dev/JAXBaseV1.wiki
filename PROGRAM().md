PROGRAM([nLevel])

<br>

### Remarks
Returns the name of the program at the specified program level.

<br>

### Parameters
Optional numeric expression specifying the level.

<br>

### Example
	* Demonstrate PROGRAM()
	CLEAR ALL
	CLOSE ALL
	SET EXCLUSIVE ON
	CLEAR
	? PROGRAM()
	DO TEST1
	RETURN
	
	PROCEDURE TEST1
	? PROGRAM(), PROGRAM(0), PROGRAM(-1)
	RETURN

<br>


### Return Value
Character

<br>

### Note
A negative number requests the name of the calling program nLevels back.<br>
0 requests the name of the master program (such as the name of the APP or EXE or the first program).<br>
1+ requests the name of the program in the chain up to the current level.<br>

If nLevel exceeds the value in either direction, an empty string is returned.<br>

<br>

### See Also
[[DO Program]]<br>
[[DO FORM]]<br>
[[BUILD APPLICATION]]<br>
[[BUILD EXECUTABLE]]<br>
<br>
Functions [[A through E]]<br>
Functions [[F through L]]<br>
Functions [[M through Y]]<br>


