COMPILE cFileName [CODEPAGE nCodePage]<br>

### Remarks
Compiles source files and definitions into JAXBase runtime files.<br><br>

### Abbreviation
COMP<br>

### Parameters
**cFileName**<br>
Literal filename of the file to compile.  If no extension is provided, then PRG is assumed.<br>

**nCodePage** - Version 2.0<br>
Specifies the code page to use when compiling.<br>

### Example
COMPILE TEST.*<br><br>


### Notes
The file extension must match what's being compiled if you are compiling a FORM, MENU, POPUP, BAR, or CLASS LIBRARY created with their respective builders, otherwise an error will be raised.<br>

The compile command uses the extension of the specified file to determine what type of file is being compiled.  If you have multiple file stems with different file extensions and do not specify the type of file to compile, then all will be compiled.<br>

If you use a wildcard in cFileName then all matching files will be compiled.<br>

CODEPAGE is not accepted with DATABASE, FORM, CLASSLIB, LABEL, MENU, PROJECT, or REPORT as you are extracting from a table definition, creating an intermediary file, and finally compiling into a tokenized format.  To set the global code page setting for development, use SET CPCOMPILE.<br><br>

### See Also
[[CREATE COMMMAND]] Command<br>
[[CREATE CLASS]] Command<br>
[[CREATE CLASSLIB]] Command<br>
[[CREATE FORM]] Command<br>
[[CREATE LABEL]] Command<br>
[[CREATE MENU]] Command<br>
[[CREATE PROJECT]] Command<br>
[[CREATE REPORT]] Command<br>
[[SET CPCOMPILE]] Command<br>
