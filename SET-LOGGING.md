SET LOGGING [TO cFile] [WITH nLogging] [ON | OFF]  


Remarks
Causes JAXBase to ignore most keyboard and mouse activity and sets a text file as the input source for keyboard and mouse activity while a program is running.

Parameters
TO cFile
If specified, create a log file using that name.

WITH nLogging
The value controls logging based on the following values.

Value   (additive) | Description
-- | --
0 | (default value) Only JAXBase system errors are logged
1 | JAXBase system warnings are logged
2 | Runtime errors in the code are logged
4 | DEBUG statements are logged
8 | Log TALK responses if set ON will include that   information
16 | Log command being executed if ECHO is set on
16 | If set, the logs will not include user, workstation, instance,   or other environment information.

ON | OFF
Turns logging on or off but does not affect the log file name.


Example

 
Note
The default log file is formed using:  JAXTEMP+"\LOGS\"+TTOD(DATETIME(),3)+"_JAX.LOG".
If you are developing a multi-user system, good practice is to include the workstation, instance, and user id in the log file name so that it is very easy to tell which log file is for which user and on what workstation.
If you are performing extensive logging (using values 4 or 8), it is better to write the log file to a local folder rather than to a network share.

See Also
JAXBase Environment Objects and Variables
_JAX environment object 
Automated Testing
Debugging
Error Handling
File Handling
Logging

