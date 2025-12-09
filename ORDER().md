ORDER([nWorkArea | cAlias [, nSwitch]])<br>

### Remarks
Returns the name of the controlling index for the specified table.<br><br>

### Parameters
**nWorkArea**<br>
Numeric expression indicating the work area to check.<br>

**cAlias**<br>
Character expression indicating the alias of the table to check.<br>

**nSwitch**<br>
Numeric value that dictates what is returned in regards to the currently controlling index.<br>


Value | Description
-- | --
0 or omitted | Controlling index name
1 | Controlling index file name
2 | Controlling index position in the index list
3 | .T. if controlling index opened with keyword DESCENDING

### Example

	* Demonstrate ORDER()
	CLEAR ALL
	CLOSE ALL
	SET EXCLUSIVE ON
	SET CONSOLE ON
	ACTIVATE CONSOLE
	CLEAR
	
	USE (_JAXFolder+"data\counties")
	SET INDEX TO Counties_ByState DESCENDING
	
	? ORDER()	&& Return Name
	? ORDER(0,1)	&& Return file name
	? ORDER(0,2)	&& .T. if opened with DESCENDING keyword


### Return Value
Character or logical<br><br>

 
### Note
Tables often have several indexes open at the same time. ODER() allows you to know which one is in control, where it's located, and if it's set for DESCENDING order.  nSwitch value of 2 does not care if the index was created with a descending order, only if it was opened with the DESCENDING keyword.<br>

Invalid nSwitch values default to 0.<br>

A nWorkArea value of 0 means the current work area.<br><br>

### See Also
[[DESCENDING()]] Function<br>
[[INDEX]] Command<br>
[[SET INDEX]] Command<br>
[[SET ORDER]] Command<br>
[[USE]] Command<br>

