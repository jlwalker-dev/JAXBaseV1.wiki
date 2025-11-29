SET CENTURY [ON|OFF] [TO nCentury] [WITH nRollover]<br>


<br>Remarks
Use SET CENTURY to specify how date variables and functions are displayed in JAXBase. Issuing SET CENTURY TO without any additional arguments restores the default century to the current century’s digits (20) and displays all 4 digits of the year.<br><br>

### Parameters
**ON**<br>
(Default) Specifies a four-digit year in a format that includes 10 characters (including date delimiters).<br>

**OFF**<br>
Specifies a two-digit year in a format that includes eight characters and assumes the current century for date calculations.  This setting is  not recommended.<br>

**TO nCentury**<br>
A number from 1 to 99 that specifies the current century. When a date has a two digit year, nCentury determines in which century the year occurs. <br>

**WITH nRollOver**<br>
A numeric value between 0 and 99 which indicates that if the year value is that or above, it is the current century and below is the next century.<br>

### Note
SET CENTURY OFF always implies dates in the current century. However, the SET CENTURY TO syntax takes precedence over this setting. <br>

The value of SET CENTURY TO is scoped to the application.<br>

Setting Century to no value assumes the current century’s digits (20).<br>

### See Also
[[DATE()]] Function<br>
[[DATETIME()]] Function<br>
[[YEAR()]] Function<br>
