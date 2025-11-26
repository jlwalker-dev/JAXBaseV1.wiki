MD cDirectory<br>


### Remarks
Creates a directory if it does not exist.  <br>

### Parameters
**cDirectory**<br>
A literal character expression defining the directory to create, such as C:\TEMP<br>

### Example
>`* Demonstration of MD command`<br>
>`MD C:\TEMP`<br>
>
>`cFolder="C:\TEMP\JAXBase\Jobs"`<br>
>`MD (cFolder)`<br>

### Note
The folder expression must be literal expression, such as MD C:\TEMP or an expression inside parenthesis, such as MD (cFolder), otherwise an error will be raised.  If the folder already exists, the command continues as normal.  <br>

If the folder cannot be created, an error will be generated.<br><br>

### See Also
[[ADIR()]] Function<br>
[[CD]] Command<br>
[[DIRECTORY/DIR]] Commands<br>

