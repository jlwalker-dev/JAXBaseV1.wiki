&& [programming information]<br>
* [programming information]<br>


### Remarks
The && and * commands allow you to insert programming comments into the code, making the code easier to understand, or to give information that you want to place into the code.  The comment information is stripped out of the compiled code.<br>

While the * comment command must be the only command on the line, the && and // commands can appear anywhere, but at that point, the remainder of the statement becomes part of the comment and discarded during compilation.<br>

### Example
* HelloWorld.prg demonstration program<br>
SET CONSOLE ON   && open the command window<br>
? “Hello world<br>
