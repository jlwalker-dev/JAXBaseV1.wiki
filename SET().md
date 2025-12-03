SET(cSetting [, 1|2|3|4])<br>


### Parameters
**cSetting**
Specifies a character expression of the SET command for which you want to return information. The current setting of the specified command is returned as a character or numeric string.<br>

**1| 2 | 3 | 4 **<br>
Specifies additional information to return about a SET command. <br><br>

Setting | Description | Status
-- | -- | --
ALTERNATE | Returns   the alternate output file setting | ON or   OFF
ALTERNATE,1 | Returns the alternate output file name | cFileName
ASSERTS |   | ON or   OFF
AUTOINCERROR |   | ON or OFF
AUTOSAVE |   | ON or   OFF
BELL,1 |   | cWAVFileName
BLOCKSIZE |   | nBlockSize
CARRY |   | ON or OFF
CENTURY | Returns   if the century is displayed as 4 digits (ON) | ON or   OFF (default is ON)
CENTURY,1 |   | nCentury (default   is 19)
CENTURY,2 |   | nRollOverYear (default is   75)
CLASSLIB | Returns list of open class libraries delimited with   semi-colons | cClassLibName
COLLATE |   | ON or   OFF
CONFIRM |   | ON or OFF
CONSOLE |   | ON or   OFF
COVERAGE |   | ON or OFF
COVERAGE,1 |   | cFileName
CPCOMPILE |   | nCodePage
CPDIALOG |   | ON or   OFF
CURRENCY |   | LEFT or RIGHT
CURRENCY,1 |   | cCurrencySymbol
CURSOR |   | ON or OFF
DATABASE |   | cDataBaseName
DATASESSION |   | nDataSession
DATE |   | AMERICAN,   ANSI, BRITISH, FRENCH, GERMAN, ITALIAN, JAPAN, USA, MDY, DMY or YMD
DATE,1 |   | Date Order: 0 – MDY1–MDY2–YMD
DEBUG |   | ON or   OFF
DEBUGOUT |   | cFileName
DECIMALS |   | nDecimals
DEFAULT | Current default folder.  JAXBase starts in the JAXBase folder found   in Documents. | cDirectory
DEFINITION | Provides   a list of definition files recognized by the system, separated by semi   colons. | cFileName
DELETED |   | ON or OFF
DELIMITERS |   | ON or   OFF
DELIMITERS,1 |   | cDelimiters
DEVELOPMENT |   | ON or   OFF
DEVICE |   | SCREEN, PRINTER, or FILE
DEVICE,1 |   | cDeviceName
ESCAPE |   | ON or OFF
EVENTLIST |   | Comma   delimited list of events
EVENTTRACKING |   | ON or OFF
EVENTTRACKING,1 |   | cFileName
EXACT |   | ON or OFF
EXCLUSIVE |   | ON or   OFF
FDOW |   | nDayOfWeek
FIELDS |   | ON or   OFF
FIELDS,1 |   | cFieldName1, cFieldName2,…
FIELDS,2 |   | LOCAL   or GLOBAL
FILTER |   | cFilterExpression
FIXED |   | ON or   OFF
FULLPATH |   | ON or OFF
FWEEK |   | nWeekNumber
HEADINGS |   | ON or OFF
HELP |   | ON or   OFF
HELP,1 |   | cFileName
HELP,2 |   | cCollectionURL
HELP,3 |   | System
HOURS |   | 12 or   24
INDEX |   | cIndexExpression
KEY |   | eExpression2,   eExpression3
KEY,1 |   | eExpression2
KEY,2 |   | eExpression3
KEYCOMP |   | DOS or WINDOWS
LIBRARY |   | cLibraryName
LOCK |   | ON or OFF
LOGERRORS |   | ON or   OFF
MACKEY |   | cKey
MARGIN |   | nMargin
MEMOWIDTH |   | nWidth (default   is 0)
MESSAGE |   | nRow
MESSAGE,1 |   | cMessageText
MOUSE |   | ON or   OFF
MOUSE,1 |   | nSensitivity
MULTILOCKS |   | ON or   OFF
NEAR |   | ON or OFF
NOCPTRANS |   | comma   delimited list of fields
NOTIFY |   | ON or OFF
NOTIFY,1 |   | ON or   OFF
NULL |   | ON or OFF
NULLDISPLAY |   | cDisplayString   (default   is .NULL.)
ODOMETER |   | nNumberOfRecords (default is 100)
ORDER |   | TAG cTagName   OF cCDXFileName, cIDXFileName or blank
PALLETTE |   | ON or OFF
PATH |   | cPath
POINT |   | cDecimalPtChar (default is “.”)
PRINTER |   | ON or   OFF
PRINTER,1 |   | cFileName   or cPortName
PRINTER,2 |   | Default   Windows printer name
PRINTER,3 |   | Default JAXBase printer name
PROCEDURE |   | cPathAndName
READBORDER |   | ON or OFF
REFRESH |   | nSeconds1
REFRESH,1 |   | nSeconds2
REPROCESS |   | Current   session setting
REPROCESS,1 |   | System session setting
REPROCESS,2 |   | Current   session setting type   0 is   returned if REPROCESS is set to attempts.    1 is   returned if REPROCESS is set to seconds.
REPROCESS,3 |   | System session setting type   0 is returned if REPROCESS is set to attempts.    1 is returned if REPROCESS is set to seconds.
RESOURCE |   | ON or   OFF
RESOURCE,1 |   | cFileName
SAFETY |   | ON or   OFF
SECONDS |   | ON or OFF
SEPARATOR |   | cSeparatorChar
SPACE |   | ON or OFF
SQLBUFFERING |   | ON or   OFF
STATUS |   | ON or OFF
STATUSBAR |   | ON or   OFF
STRICTDATE |   | ON or OFF
SYSFORMATS |   | ON or   OFF
SYSMENU |   | ON, OFF, or AUTOMATIC
TABLEPROMPT |   | ON or   OFF
TABLEVALIDATE |   | nLevel
TALK |   | ON or   OFF
TALK,1 |   | WINDOW, NOWINDOW or cWindowName
TEMPFOLDER | Folder   where temp files are written by JAXBase |  
TEXTMERGE |   | ON or OFF
TEXTMERGE,1 |   | cLeftDelimiter and cRightDelimiter
TEXTMERGE,2 |   | cFileName
TEXTMERGE,3 |   | SHOW   or NOSHOW
TEXTMERGE,4 |   | Evaluate source of TEXT…ENDTEXT call and return   nesting level
TOPIC |   | cHelpTopicName   \|   Expression
TOPIC,1 |   | nContextID
UDFPARMS |   | VALUE   or REFERENCE
UNIQUE |   | ON or OFF

<br>

### Return Value
JAXBase data type<br><br>

### See Also
[[DISPLAY STATUS]] Comand<br>
[[LIST]] Commands<br>
[[SET Command Overview]]<br>

