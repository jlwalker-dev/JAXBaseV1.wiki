NODEFAULT<br>


### Remarks
Prevents a class method from firing any underlying code.<br><br>

### Abbreviation
NODEF<br><br>


### Notes
In JAXBase, NODEFAULT is a command that does nothing and can be placed in any code.  However, it's utility lies in preventing a class method from firing its default code.<br>

If you subclass a JAXBase class and do not place code into any of its methods, then those methods will perform their default processing during execution of that class.  However, if any code (comments do not count) is placed into a method, then you need to place the DODEFAULT command into your code at the point you want the default method to execute.

Placing NODEFAULT into your method simply tells JAXBase to ignore any underlying default code.<br><br>

### See Also
[[DODEFAULT]] Command
