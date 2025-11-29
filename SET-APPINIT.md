SET APPINIT [TO cFile|DEFAULT] [CLEAR] [NOERRORS]<br>


### Remarks
Instructs JAXBase to load the the specified INI file settings.<br><br>

### Parameters
**TO nFile|DEFAULT**<br>
Specifies the filename to use.  If cFile is DEFAULT (not case-sensitive) or not provided, then APP.INI is used as the setting.<br>

**CLEAR**<br>
Instructs JAXBase to set the SET commands to their default state.  If used with TO cFile, the new settings are loaded after they are cleared.<br>

**NOERRORS**<br>
If an unknown setting is found, or an invalid value is issued, an error is raised unless the NOERRORS flag is included.  If included, the error is ignored and that setting is skipped.  If logging is on, the error will be noted in the log.<br><br>

### Example
>`* Demonstrate SET APPINIT`<br>
>`CLEAR ALL`<br>
>`CLOSE ALL`<br>
>
>`* Delete the APPTEST.INI file`<br>
>`DELETE FILE APPTEST.INI`<br>
>
>`* Alter some settings and create a new APPTEST.INI`<br>
>`SET APPINIT CLEAR`<br>
>`SET TALK ON`<br>
>`SET ECHO ON`<br>
>`SET APPINIT TO APPTEST.INI`<br>
>
>`* Clear the settings to default`<br>
>`SET APPINIT CLEAR`<br>
>`? "Echo =",SET("TALK")`<br>
>`? "Talk =",SET("ECHO")`<br>
>
>`* Load the APPTEST.INI and check the settings again`<br>
>`SET APPINIT TO APPTEST.INI`<br>
>`? "Echo =",SET("TALK")`<br>
>`? "Talk =",SET("ECHO")`<br>

 
### Note
The runtime module autoloads APP.INI, but the IDE will load it if this command is executed.<br>

An error is not raised if cFile is not found, but the INI file will be recreated with the current non-default SET settings.  You can use any file extension for the file name, but it is strongly recommended to stick with the INI extension.  If no extension is provided, INI is assumed.<br>

SETTINGS are data session dependent.  When a new data session is opened, the current APPINIT setting is used to determine what INI file to use.  If it is blank or set to DEFAULT, APP.INI is assumed.  If APP.INI is not found, the default settings are used.<br><br>



### See Also
[[SET Commands]]<br>
[[SET LOGGING]] Command<br>
