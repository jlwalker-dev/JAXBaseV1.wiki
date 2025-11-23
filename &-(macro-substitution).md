&var


### Status
Slated for Version 1.0<br>

### Remarks
Macro substitution comes in two forms.  The two types are & and () macros.<br>

### & Macro
This is the standard replacement where there is a & and variable name pair (Example &a1) and the value inside the variable is inserted into the code and then processed.  An example would be:<br>

* Demonstrate macro substitution<br>
STORE “B” to A<br>
B=1<br>
C=&A+2	&& C contains 3<br>

When JAXBASE encounters a command with a & macro, it solves the value of the macro before executing the command.<br>

A macro that is followed by a period will attach whatever follows to the value of the marco.  For instance, the following prints out JAXBase.<br>

a="JAX"<br>
? "&a.Base"<br>





### () Macro
This is another type of macro substitution and is faster but has limits.  It can only be placed in the code where a literal is expected.  These macros cannot be put into expressions or contain code for execution as they are simply meant to allow an expression to be placed where a literal is expected.  

* Demonstrate literal substitution
A="Test.dbf"
USE (A)

 
### Note 
A macro can only be used to substitute a full line of code when that line of code is self-contained.  In other words, you can only use a macro substitution for a line of code like an assignment or for calling a program or form.<br>

A macro used inside a FOR or WHILE command is processed once and the value it represents is used during the execution of the loop, even if the value of the macro variable changes.<br>

A multi-line macro cannot be executed except through the EXECSCRIPT() function.<br>


### See Also
[[EXECSCRIPT()]] Function
