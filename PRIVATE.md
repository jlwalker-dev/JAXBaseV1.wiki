PRIVATE var1 [,var2 [,var3...]]<br>


### Remarks
The PRIVATE command creates a variable or array whose scope is the currently executing code module and any code modules after that point.  All variable elements are set to .F. upon initialization<br><br>

### Parameters

Variable list containing variables or array declarations.<br><br>

### Example
>`PRIVATE a,b,c[3]`<br>
>`DISPLAY memory like *`<br>



### Note
Some xBase languages use the LOCAL command as a flag setting and can have wildcards in the variable name so that if a matching variable is created, it is marked as local.  JAXBase expects you to specify the exact variable name.<br>

If the variable was created in the current scope before being set private, an error will be thrown.<br>

### See Also
[[LOCAL]] Command<br>
[[PUBLIC]] Command<br>
