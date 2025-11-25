CD cLiteral<br>


### Remarks
Changes the default folder to an already existing folder.<br>

### Parameters
**cLiteral**<br>
A literal expression such as C:\TEMP<br>

### Example
>`* Demonstration of MD command`<br>
>`cFolder=”C:\TEMP\JAXBase\Jobs”`<br>
>
>`* Prevent an error if the folder exists`<br>
>`TRY`<br>
>`    MD (cFolder)`<br>
>`CATCH`<br>
>`ENDTRY`<br>
>
>`=strtofile(“TEST”,”test.txt”)`<br>
>
>`* The following commands all do the same thing`<br>
>`CD C:\TEMP\JAXBase\Jobs`<br>
>`CD &cFolder`<br>
>`CD (cFolder)`<br>
>
>`* Check to make sure text.txt exists`<br>
>`DIR`<br>


The default folder is set to C:\TEMP\JAXBase\Jobs and the file listing is displayed in the default console, which will include the file test.txt.<br>

### Note
The folder expression must be a literal expression, such as CD C:\TEMP or a macro expression.   If the folder does not exist, an error will be raised.<br>

Windows is not case-sensitive for folder and file names, but other operating systems are.  You have two choices in this matter.  You can use the SET NAMING which will automatically set all file names and paths to either upper, lower, or proper case, or you can be consistent in your naming scheme.<br>

### See Also
[[ADIR()]] Function<br>
[[MD]] Command<br>
[[SET NAMING]] Command<br>
[[Macros and Macro Expressions]]<br>
