LOCAL var1 [,var2 [,var3...]]<br>


### Remarks
The LOCAL command creates a local variable or array whose scope is the currently executing code module.  All variable elements are set to .F. upon initialization.<br><br>

### Parameters
**var1 [,var2 [,var3...]]**<br>
Variable list containing variables or array declarations.<br><br>

### Example
>`LOCAL a,b,c[3]`<br>
>`DISPLAY memory like *`<br>


### Note
Some xBase languages use the LOCAL command as a flag setting and can have wildcards in the variable name so that if a matching variable is created, it is marked as local.  JAXBase expects you to specify the exact variable name as it creates the local variable and assigns the default value of False (.F.).<br>

If the variable is a private variable that was created in the current scope, an error will be thrown.<br><br>

### See Also
[[PRIVATE]]<br>
[[PUBLIC]]<br>
