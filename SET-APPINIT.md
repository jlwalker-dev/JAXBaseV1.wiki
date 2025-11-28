SET APPINIT [TO cFile|DEFAULT] [CLEAR] [NOERRORS]


Status
Slated for Version 0.6

Remarks
Instructs JAXBase to load the the specified INI file settings.
Parameters
TO nFile|DEFAULT
Specifies the filename to use.  If cFile is DEFAULT (not case sensitive) or not provided, then APP.INI is used as the setting.

CLEAR
Instructs JAXBase to set the SET commands to their default state.  If used with TO cFile, the new settings are loaded after they are cleared.

NOERRORS
If an unknown setting is found, or an invalid value is issued, an error is raised unless the NOERRORS flag is included.  If included, the error is ignored and that setting is skipped.  If logging is on, the error will be noted in the log.

Example
* Demonstrate SET APPINIT
CLEAR ALL
CLOSE ALL

* Delete the APPTEST.INI file
DELETE FILE APPTEST.INI

* Alter some settings and create a new APPTEST.INI
SET APPINIT CLEAR
SET TALK ON
SET ECHO ON
SET APPINIT TO APPTEST.INI

* Clear the settings to default
SET APPINIT CLEAR
? "Echo =",SET("TALK")
? "Talk =",SET("ECHO")

* Load the APPTEST.INI and check the settings again
SET APPINIT TO APPTEST.INI
? "Echo =",SET("TALK")
? "Talk =",SET("ECHO")

 
Note
The runtime module autoloads APP.INI, but the IDE will load it if this command is executed.

An error is not raised if cFile is not found, but the INI file will be recreated with the current non-default SET settings.  You can use any file extension for the file name, but it is strongly recommended to stick with the INI extension.  If no extension is provided, INI is assumed.

SETTINGS are data session dependent.  When a new data session is opened, the current APPINIT setting is used to determine what INI file to use.  If it is blank or set to DEFAULT, APP.INI is assumed.  If APP.INI is not found, the default settings are used.



See Also
SET Commands
SET LOGGING Command
