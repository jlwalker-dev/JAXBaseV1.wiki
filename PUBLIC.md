PUBLIC var1 [AS eType] [,var2 [AS eType]..]]<br>


### Remarks
The PUBLIC command creates a variable or array whose scope is the entire application.  All variable elements are set to False (.F.) upon initialization. <br><br> 


### Parameters
**var1, var2**<br>
Variable list containing variables or array declarations.<br>

**AS eType**
JAXBase type the forces the variable to only accept values of that type.<br>

Type | Description
 -- | --
C<br>Character | Character variable
D<br>Date | Date only variable

<br>

### Example
>`PUBLIC a,b,c[3]`<br>
>`DISPLAY memory like *`<br>


### Note
Some xBase languages use the LOCAL command as a flag setting and can have wildcards in the variable name so that if a matching variable is created, it is marked as local.  JAXBase expects you to specify the exact variable name.<br>

If the variable is a private variable that was created in the current scope, an error will be thrown.<br><br>

### See Also
[[LOCAL]] Command<br>
[[PRIVATE]] Command<br>
