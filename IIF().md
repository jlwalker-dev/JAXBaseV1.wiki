IIF(lCondition, eExpression1, eExpression2)


Remarks
Returns one of two expressions based on the provided condition.

Parameters
lCondition
Logical condition expression.

eExpression1
Expression to return if lCondition is true (.T.)

eExpression2
Expression to return if lCondition is false (.F.)


Example
* Demonstrate IIF()
CLEAR ALL
CLOSE ALL
SET EXCLUSIVE ON
SET CONSOLE ON
ACTIVATE CONSOLE
CLEAR

IIF(HOUR(SECONDS())<12,"AM","PM")

Return Value
JAXBase data type or object

Note
Also known as an immediate IF, can replace simple IF / ENDIF statements and is especially useful in report and label expressions to conditionally specify field contents.

See Also
ICASE() Function
IF / ENDIF Command
IF Statements
