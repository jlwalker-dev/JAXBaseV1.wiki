SET LOGGING [TO cFile] [WITH nLogging] [ON | OFF]  <br>


### Remarks
Causes JAXBase to ignore most keyboard and mouse activity and sets a text file as the input source for keyboard and mouse activity while a program is running.<br><br>

### Parameters
**TO cFile**<br>
If specified, create a log file using that name.<br>

**WITH nLogging**<br>
The value controls logging based on the following values.<br>

Value   (additive) | Description
-- | --
0 | (default value) Only JAXBase system errors are logged
1 | JAXBase system warnings are logged
2 | Runtime errors in the code are logged
4 | DEBUG statements are logged
8 | Log TALK responses if set ON will include that   information
16 | Log command being executed if ECHO is set on
16 | If set, the logs will not include user, workstation, instance,   or other environment information.

**ON | OFF**<br>
Turns logging on or off but does not affect the log file name.<br>

 
### Note
The default log file is formed using:  JAXTEMP+"\LOGS\"+TTOD(DATETIME(),3)+"_JAX.LOG".<br>

If you are developing a multi-user system, good practice is to include the workstation, instance, and user id in the log file name so that it is very easy to tell which log file is for which user and on what workstation.<br>

If you are performing extensive logging (using values 4 or 8), it is better to write the log file to a local folder rather than to a network share.<br><br>

### See Also
[[JAXBase Environment Objects and Variables]]<br>
[[Environment Objects and Arrays]]<br>
[[Automated Testing]]<br>
[[Debugging]]<br>
[[Error Handling]]<br>
[[File Handling]]<br>
[[Logging]]<br>

