### Remarks
JAXBase does not support built-in SQL functions like other languages.  Instead, all SQL communications are handled through the [[SQL]] Class.<br>

The _TOOLS_ folder holds the SQLFUNCTIONS.PRG which is a procedure file that contains SQL functions compatible with VFP 9.<br>

[[SQLCANCEL]]<br>
[[SQLCOMMIT]]<br>
[[SQLCONNECT]]<br>
[[SQLDISCONNECT]]<br>
[[SQLEXEC]]<br>
[[SQLGETPROP]]<br>
SQLMORERESULTS _Supported expected after Version 1 release_<br>
[[SQLROLLBACK]]<br>
[[SQLSETPROP]]<br>
[[SQLSTRINGCONNECT]]<br>
[[SQLTABLES]]<br>
[[SQLVIEWS]]<br>
[[SQLGETVIEW]]<br>
[[SQLTRANSACTION]]<br>

<br>

### Example

	SET PROCEDURE TO (_JAX.ToolsFolder+"SQLFUNCTIONS")
	lcSQL="server=128.0.0.0;driver=SQL SERVER;database=jaxsamples;trusted connection=yes"
	h=SQLStringConnect(lcSQL)
	
	if h>0
		lcSQL="select * from districts where state='VA'"
		e=SQLExec(h,lcSQL,"vadistricts")
		if e<0
			? "error"
		else
			? e,"records"
		endif

		SQLDisconnect(h)
	endif

	set procedure to

<br>

### See Also
[[SQL]]<br>
[[BEGIN TRANSACTION]]<br>
[[END TRANSACTION]]<br>
[[OPEN DATABASE]]<br>
