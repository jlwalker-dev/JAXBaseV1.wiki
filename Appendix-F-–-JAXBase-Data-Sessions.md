JAXBase allows for a number of data sessions, limited only by available memory.  Each initialized data session takes up a small amount of data, but can be released using the CLEAR DATASESSION command.<br><br>

You cannot clear a data session that was opened as a private data session for a form.  Such a data session will be automatically closed when the form is released from memory.<br>

JAX settings accessed using the SET command are dependent on the data session.  When a new data session is created, the settings from the default data session (data session 1) are copied and can be changed independent of the settings of other data sessions.  The currently selected data session's settings are in control when you access another data session.  An example of this can is demonstrated in the following example.

**Data Session Settings Example**

	CLOSE ALL
	CLEAR ALL
	lnVal=1.23456
	
	SET DATASESSION TO 1
	SET DECIMALS TO 4
	CREATE TABLE DS1 (test C(10))
	
	SET DATASESSION TO 2
	SET DECIMALS to 2
	CREATE TABLE DS2 (test C(10))
	
	REPLACE test WITH STR(lnVal) IN SESSION 1
	REPLACE test with STR(lnVal)
	
	? test
	
	SET DATASESSION TO 1
	? test


