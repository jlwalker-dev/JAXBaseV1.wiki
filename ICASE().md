ICASE(lCondition1, eResult1 [, lCondition2, eResult2]..., eOtherwiseResult)


Remarks
Evaluates the result from a list of conditions.

Parameters
lCondition
Expression that evaluates to a logical true (.T.) or false (.F.)

eResult
An expression that is a valid JAXBase data type or object.

eOtherwiseResult
An expression that is a valid JAXBase data type or object.

Example
* Demonstrate ICASE()
CLEAR ALL
CLOSE ALL
SET EXCLUSIVE ON
SET CONSOLE ON
ACTIVATE CONSOLE
CLEAR

? "Good "+ICASE(HOURS(SECONDS())<12,"morning!", HOURS(SECONDS())<18, "afternoon!", "Evening!")


Return Value
A valid JAXBase data type or object.

Note
ICASE() returns the eResult after the first lCondition that evaluates to true (.T.) or the eOtherwiseResult.

You can pass up to 100 pairs of parameters for ICASE().

See Also
IIF() Function
EVALUATE() Function
EVL() Function
