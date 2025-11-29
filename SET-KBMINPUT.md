SET KBMINPUT TO cFile<br>


### Remarks
Causes JAXBase to ignore most keyboard and mouse activity and sets a text file as the input source for keyboard and mouse activity while a program is running.<br><br>


### Note
The file specified by KBMINPUT is only used when a program is running.  Otherwise, the keyboard and mouse work as normal.<br>

When KBMINPUT is in use, attempting to SET ASSERTS ON will set to NODIALOG instead.<br>

When a file is set in SET INPUT while a program is running, the following keys are accepted from the keyboard.  Pressing one of the numeric keys will cause the next statement to be executed before the delay value is reset.  Execution delays work best in conjunction with the Trace window.<br>


Key | Action
-- | --
Escape | Brings up the Assert Dialog.
Space Bar | Pauses and restarts execution when the trace window is   displayed.
0 | Turns off execution delay.
1 | Sets a 0.1 second delay between statements.
2 | Sets a 0.2 second delay between statements.
3 | Sets a 0.5 second delay between statements.
4 | Sets a 1.0 second delay between statements when the   trace window is displayed.
5 | Sets a 1.5 second delay between statements when the   trace window is displayed.
6 | Sets a 2.0 second delay between statements when the   trace window is displayed.
7 | Sets a 5 second delay between statements when the trace   window is displayed.
8 | Sets a 10 second delay between statements when the   trace window is displayed.
9 | Sets a 15 second delay between statements when the   trace window is displayed.

### See Also<br>
[[Automated Testing]]



