## Math Basics 
Or skip to _Advanced Math_ below<br><br>

### Variable vs Table references
There are a number of ways to get into trouble when dealing with tables.  First, the letters A through J are also shortcuts to the first 10 work areas.  Further, you can give any legal name as an alias when you open a table.  Thus, a table or alias name of _ABBOT_ can cause problems when working with a variable named **abbot** (variable, table, and field names are case-insensitive).  The simplest way to prevent such things from happening in the XBase world is to use the **xyVAR** nomenclature for variable names.

_**xyVAR nomenclature**_
x = L for local, P for private, and G for public (global) variables
y = L for logical, C for character, N for numeric, D for Date, T for DateTime, and O for object variables.
VAR is the variable name you wish to use.

**Example:**

	LOCAL lni
	PRIVATE pcInfo
	
	FOR lni=1 TO 10
		pcInfo=alias(lni)
		pcSuccess=CheckWorkarea()
	ENDFOR

In the above example, **lni** is a local variable, while **pcInfo** and **pcSuccess** are private variables.  **pcSuccess** is a private variable because if a variable is not defined as LOCAL or PUBLIC then it is automatically set up as PRIVATE when created.

Using normal names and alias names for tables while using this nomenclature for variable naming will help prevent unintentional table/variable collisions.<br><br>


### Arithmetic Operators
JAXBase is a programming language for working with tables, databases, and calculations. It uses math operators (also called arithmetic or comparison operators) in expressions to perform calculations or check conditions. These appear in commands, functions, or logical tests.  These operators are as follows:

_+_ — Adds two numbers together.<br>
Example: 5 + 3 gives 10.<br><br>
_-_ — Subtracts the second number from the first.<br>
Example: 10 - 4 gives 6.<br><br>
_*_ — Multiplies two numbers.<br>
Example: 4 * 3 gives 12.<br><br>
_/_ — Divides the first number by the second (can give decimal results).<br>
Example: 10 / 3 gives about 3.333.<br><br>
_^_ or _**_ — Raises the first number to the power of the second (exponentiation). Both ^ and ** work the same way.<br>
Example: 2 ^ 3 (or 2 ** 3) gives 8 (because 2 multiplied by itself 3 times).<br><br>
% — Gives the remainder after dividing the first number by the second (modulus).<br>
Example: 10 % 3 gives 1 (because 3 goes into 10 three times with 1 left over).<br><br>
<br><br><br>

### Comparison Operators
(For checking if things are equal, bigger, smaller, etc.)<br>
These operators compare values and return true (.T.) or false (.F.).<br>

= — For non numbers, dates, and logical values, checks if two values are equal.
Examples:<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;5=5 is true<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;{01/01/2026}={01/25/2026} is true<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;.T.=.T. is true<br>
For text (strings), it can be a bit flexible depending on settings.  By default, the right side must match part or all of the string on the left side.<br>
Examples:<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"hello there"="hello" is true<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"hello"="hello there" is false<br>
See [[SET EXACT]] for more information<br><br>
== — Checks for an exact match, especially useful for text where every character (including spaces) must be identical.<br>
Example: "Hello" == "Hello " is false (extra space makes it different).<br><br>
_>_ — Checks if the left value is greater than the right.<br>
Example: 10 > 5 is true.<br><br>
_>=_ — Checks if the left is greater than or equal to the right.<br>
Example: 5 >= 5 is true.<br><br>
_<_ — Checks if the left is less than the right.<br>
Example: 3 < 7 is true.<br><br>
_<=_ — Checks if the left is less than or equal to the right.<br>
Example: 4 <= 4 is true.<br><br>
_!=_ or <> — Both mean "not equal" (they work exactly the same). Checks if two values are different.<br>
Example: 10 != 20 is true.<br>

### Special Note on String Comparisons
The > and < symbols only compares characters up to the shortest length string.<br>
"h">"hello" is false<br>
"hello">"h" is false<br>
"hello">"ha" is true<br>

The <= symbol only compares the characters of the shortest string.<br>

The >= symbol compares all characters up to the length of the string on the right side.<br>

The <> and != symbols compares characters to the length of the string on the left side (similar to =).<br>

`Additional operators exist!`
The $ operator checks if one piece of text is contained within another (substring check).<br>
Example: "Base" $ "JAXBase" is true (because the string on the left side appears in the string on the right side).<br>

The == operator _always_ requires an exact match.

_All_ comparisons on strings are, by default, case-sensitive.  Version 2.0 will support the SET COLLATE command, which will allow you to make string comparisons case-insensitive.<br><br><br>

### Parentheses in Math Statements
Parentheses () are used to group parts of an expression and control the order of operations. JAXBase follows the usual math rules (exponentiation first, then multiplication/division, then addition/subtraction), but parentheses force certain parts to be calculated first.<br>

Without parentheses: 2 + 3 * 4 gives 14 (multiplication happens before addition).<br>
With parentheses: (2 + 3) * 4 gives 20 (the addition inside the parentheses happens first).<br>

Parentheses are very helpful for making complex calculations clear and correct, like (10 + 5) / (3 * 2) which gives 2.5.<br>
These operators are building blocks you can combine in simple or complex ways. Start with small tests in the JAXBase command window (like **? 5 + 3**) to see them in action.<br>

### Macro Expansion
The & operator provides macro expansion in an expression.  Macro expansion is where a variable contains a value and that value is "expanded" into the expression.  If the value in the variable is no a character value, it will be converted so that it can be placed into the expression string.

Example: 

	k="4+2"
	? 3*(&k)

The ? statement will display 18 because &k _expands_ the expression to 3*(4+2).
<br><br><br>
## Advanced Math Topics

### Object Comparison
JAXBase adds to object comparison as follows:

  * The = operator will return true (.T.) if both objects point to the same instance or if the properties of both objects are exactly the same (except for the properties AError, ClassID, Name, and Hwnd. Top and Left are also excluded if it is the parent object).

  * The == operator will only return true (.T.) if both objects point to the same instance.

  * The != or <> operators will return true (.T.) if the object values are different in any way (other than AError, ClassID, Name, and Hwnd. Top and Left are also excluded if it is the parent object).  The order of child objects attached to an object is irrelevent. 

  * The > operator will return true (.T.) in the case of OBJ1 > OBJ2 if OBJ1 was created after OBJ2, no matter the class types.  Likewise, the < operator will return true (.T.) if OJB1 was created before OBJ2, no matter the class types.

  * The >= operator will return true (.T.) in the case of OBJ1 >= OBJ2 if OBJ1 is the same object or a different one created after OBJ2, no matter the class types.  Likewise, the <= operator will return true (.T.) if OJB1 is the same object or a different one created before OBJ2, no matter the class types.  Note:  ClassID contains an incrementing value used to easily identify different objects which means a higher classID value indicates the object was created later than the comparison object.

  * All other operands ($, +, -, *, etc.) will raise an error if used with objects.<br><br>

### Date and DateTime Comparison
JAXBase stores Date and DateTime values as a DateTime string so you can directly compare a Date with a DateTime value and get the correct return value based on the fact that a Date value has the time component set to midnight (00:00:00).<br><br>


### String Comparison
You can compare a Character type with any other data type, since JAXBase will convert the other value to a string before comparison.<br>
Example: "1"=1 is true.<br><br>


### Tables vs Variables and Objects
XBase uses the letters A - J to refer to work areas 1 through 10.  Further, differentiating between table fields and variables are accomplished by putting "m." to the front of a variable.  For the following examples, assume you have opened a table named CUSTOMER which contains one field called NAME.<br>

Create the memory variable name and assign a value<br>
`name="hello"`<br>

However, the following command prints out the field NAME from the CUSTOMER table<br>
`? name`<br>

Use the following to print out the variable _name_<br>
`? m.name`

Now create an object called Customer<br>
`Customer=CREATEOBJECT("form")`<br>

The following commands all display properties from the Customer object except for the first one, which comes from the CUSTOMER table<br>
`? Customer.Name`<br>
`? Customer.Class`<br>
`? Customer.Top`<br>

When there is ambiguity between a table and a memory object or variable, the table takes precedence.<br>