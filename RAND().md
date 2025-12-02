RAND(nSeedValue)


Remarks
Returns a random number between 0 and 1.

Parameters
nSeedValue
Numeric expression specifying the seed value which determines the RAND() sequence.

Example
* Demonstrate 
CLEAR ALL
CLOSE ALL
SET CONSOLE ON
ACTIVATE CONSOLE
CLEAR

* Get a random value from 1 to 100
? RAND(-1)
FOR I=1 TO 100
	? INT(RAND()*10)+1
ENDFOR


Return Value
Numeric

Note
RAND() returns the same sequence based on the nSeedValue followed by subsequent RAND() calls without the seed.

If nSeedValue is negative, then a number based on the system clock is used.

The system initializes RAND() with the number 17,760,704 when the application initializes.

