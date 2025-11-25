BUILD PROJECT cProjectName<br>


### Status
Slated for Version 2.0<br>

### Remarks
Rebuilds a project, checking for missing references and updating the project's state.<br>

### Parameters
**cProjectName**<br>
The name of the project file (PJX) to rebuild.<br>

### Example
BUILD PROJECT Test<br>

### Note
If any errors are generated, a text file named the same as the application name but with an ERR extension is created.  This will contain the log of the process and list any errors found.<br>

### See Also
[[BUILD APPLICATION]] Command
[[BUILD EXECUTABLE]] Command
[[CREATE PROJECT]] Command
