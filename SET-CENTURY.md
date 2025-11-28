SET CENTURY [ON|OFF] [TO nCentury] [WITH nRollover]


Remarks
Use SET CENTURY to specify how date variables and functions are displayed in JAXBase.
Issuing SET CENTURY TO without any additional arguments restores the default century to the current century’s digits (20) and displays all 4 digits of the year.

Parameters
ON 
(Default) Specifies a four-digit year in a format that includes 10 characters (including date delimiters).

OFF 
Specifies a two-digit year in a format that includes eight characters and assumes the current century for date calculations.  This setting is  not recommended.

TO nCentury
A number from 1 to 99 that specifies the current century. When a date has a two digit year, nCentury determines in which century the year occurs. 

WITH nRollOver
A numeric value between 0 and 99 which indicates that if the year value is that or above, it is the current century and below is the next century.

Note
SET CENTURY OFF always implies dates in the current century. However, the SET CENTURY TO syntax takes precedence over this setting. 

The value of SET CENTURY TO is scoped to the application.

Setting Century to no value assumes the current century’s digits (20).

See Also
DATE() Function
DATETIME() Function
YEAR() Function
