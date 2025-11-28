SET ALTERNATE ON|OFF <br>
SET ALTERNATE TO [cFileName [WITH [ADDITIVE] [, STAMP]]<br>
SET ALTERNATE TO [cPrinterName] [PROMPT] [WITH STAMP]<br>

### Remarks
Directs console or printer output created with the ?, ??, DISPLAY, or LIST commands to a text file.<br>

### Parameters
**ON|OFF**<br>
If set on, the console or printer output will be saved to the indicated path and filename.<br>

**TO [cFileName]**<br>
Direct output to a file with an extension of TXT if not provided.  If cFilename is omitted, then the current printer or file is closed for output, and any more output will be lost until a new file or printer is provided.<br>

**TO [cPrinterName] [PROMPT]**<br>
Set the printer to the provided printer object name, or optionally prompt the user for which printer to direct output.  If cPrinter and PROMPT are omitted after TO, the current printer is closed for output, and any more output will be lost until a new device is provided.<br>

**WITH**<br>
Set with the following comma-delimited options.<br>

**ADDITIVE**<br>
Causes an existing file to be appended too rather than erased.<br>

**STAMP**<br>
Writes a timestamp to the device in the format Alternate printing set at *HH:MM on YYYY-MM-DD*.<br>

 
### Example
>`* Demonstrate SET ALTERNATE`<br>
>`CLEAR ALL`<br>
>`CLOSE ALL`<br>
>`SET DEFAULT to c:\temp`<br>
>`SET ALTERNATE TO test WITH STAMP	&& Create c:\temp\test.txt`<br>
>`SET ALTERNATE ON`<br>
>`? "This is a test"`<br>
>`SET ALTERNATE TO	&& clear file name and SET ALTERNATE OFF`<br>
>
>`* Look at the file that was created`<br>
>`MODIFY FILE test.txt`<br>


### Notes
When setting a file name, if a path is not provided, it will add the default path.  If there is no file extension, it will add .txt to the end.  If an illegal path\filename is given or the file cannot be created, an error will be raised. <br>

You can only direct output to one ALTERNATE device at a time.<br>

### See Also
[[?]] Command<br>
[[??]] Command<br>
[[PRINT]] Command<br>
[[FILETOSTR()]] Function<br>
[[STRTOFILE()]] Function<br>
