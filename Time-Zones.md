**Introduction**<br>
JAXBase provides two functions related to Time Zones.  The TIMEZONE() function provides information on the computer or workstations current time zone setting, and NODA() provides a way to get time zone information from the NODA API.<br><br>


**Tables**<br>
JAXBase, like many other data engines, does not support time zone offset in the DateTime data type.  This means that unless you have a separate field that holds time zone information, you need to come up with a solution that provides a reasonable expectation of success.  One such solution is to store all DateTime entries at GMT/UTC (Greenwich) time, which has a zero offset.  If all DateTime entries are saved under the Greenwich time zone, then you can convert those times to your local (or any) time zone.<br><br>

**Coding for Time Zones**<br>
Like other dialects, JAXBase supports adding a numeric value indicating seconds to a DateTime value.  The following code example shows ways to convert Greenwich time to other time zones.<br>

	GMTTime=DateTime()
	LocalTime=GMTTime+TIMEZONE(1)
	
	TZ=CHRTRAN(NODA("New York"),"|",CHR(13))
	NYTime=GMTTIME+VAL(MLINE(TZ,2))
	
	TZ=CHRTRAN(NODA("Los Angeles"),"|",CHR(13))
	LATime=GMTTIME+VAL(MLINE(TZ,2))
	
	? GMTTime, LocalTime, NYTime, LATime



