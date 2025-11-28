File handling in JAXBase is done with the FILE class.  Each FILE object represents one open file, making it easier to manage multiple open files at once.  All file manipulations can be done using the FILE class with its various properties, methods, and events.<br><br>

>`* Example 1 - Create hello.txt`<br>
>`oFile1=CREATEOBJECT('FILE')`<br>
>
>`WITH oFile1`<br>
>`	.FileName='hello.txt'`<br>
>
>`	.OPEN(2)	&& Create, overwrite if it exists`<br>
>
>`	* Check for an error and try to write`<br>
>`	IF .AError[0].ErrorNo=0`<br>
>`		.PRINT('Hello World')`<br>
>`		.PRINT('The time is '+TIME())`<br>
>`	ELSE`<br>
>`		=MESSAGEBOX("Failed to open "+.FileName,0)`<br>
>`	ENDIF`<br>
>
>`	.Close  && Close file – does nothing if not open`<br>
>`ENDWITH`<br>
>
>`MODIFY FILE hello.txt NOWAIT  && Open file in edit window`<br>

<br>
<br>
 
>`* Example 2 – Copy ODD lines of file1 and append to file2`<br>
>`oFile1=CREATEOBJECT("FILE")`<br>
>`oFile2=CREATEOBJECT("FILE")`<br>
>
>`WITH oFile1`<br>
>`	.FileName="File1.txt"`<br>
>`	.OPEN()	&& Open the file if it exists`<br>
>	
>`	IF .AError[0]>0`<br>
>`		=MESSAGEBOX("Failed to open "+.FileName,0)`<br>
>`		RETURN`<br>
>`	ENDIF`<br>
>`ENDWITH`<br>
>
>`WITH oFile2`<br>
>`	.FileName="File2.txt"`<br>
>
>`	* Open the file if it exists, create if it does not`<br>
>`	* and set it for APPEND`<br>
>`	.OPEN(1,1)`<br>
>
>`	IF .AError[0]>0`<br>
>`		=MESSAGEBOX("Failed to open "+.FileName,0)`<br>
>`		RETURN`<br>
>`	ENDIF`<br>
>`ENDWITH`<br>
>
>`i=0`<br>`<br>
>`WHILE not oFile1.EOF`<br>
>`	F1Line=oFile1.READ()	&& Read a line from the first text file`<br>
>
>`	IF AError[0]=0`<br>
>`		* Write the odd lines to the second text file`<br>
>`		i=i+1`<br>
>`		if i % 2=1`<br>
>`			oFile2.PRINT(F1Line)`<br>
>`		ENDIF`<br>
>`	ELSE`<br>
>`		=MESSAGEBOX(STRFORMAT("ERROR {0} reading line {1} of {2}",.AError.ErrorNo,i.FileName),0)`<br>
>`		EXIT`<br>
>`	ENDIF`<br>
>`ENDDO`<br>

