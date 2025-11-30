ADDBS(cPath)<br>

### Remarks
Adds a backslash to a path if it doesn't already have one.  <br><br>

### Parameters
**cPath**<br>
A string expression that evaluates to a path.  <br>

### Example
>`? ADDBS("C:\WINDOWS")	&& Returns C:\WINDOWS\`<br>


### Return Value
Character<br><br>

### Note
ADDBS() does no error checking, so if you send an invalid path, you'll get the invalid path back.<br>

ADDBS() is different from JUSTFULLPATH() which returns the path with a backslash, because if you send "c:\temp" to ADDBS() you'll get "c:\temp\" back where JUSTFULLPATH() would return "c:\".<br><br>

### See Also
[[DEFAULTEXT()]] Function<br>
[[FILE()]] Function<br>
[[FORCEEXT()]] Function<br>
[[FORCEPATH()]] Function<br>
[[JUSTDRIVE()]] Function<br>
[[JUSTEXT()]] Function<br>
[[JUSTFULLPATH()]] Function<br>
[[JUSTFNAME()]] Function<br>
[[JUSTPATH()]] Function<br>
[[JUSTSTEM()]] Function<br>
