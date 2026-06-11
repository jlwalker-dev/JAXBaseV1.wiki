SET BLOCKSIZE TO nBytes<br>

<br>

### Remarks
Tells JAXBase the block size to allocate for memo (.FPT) and block memo files (.BLK).  

<br>

### Parameters
**nBytes**<br>
A numeric expression equating to an integer between 0 and 4,096.<br>

<br>

### Notes
If set to 0 the block size is 512 and if set above 0 the block size is set to the number of bytes.<br>

By default, the block size is set to 16 at startup.<br>

The blocksize is set when a table is created and cannot be altered.<br>

If a nBytes is less than 0 or greater than 4,096, an error is raised.<br>

<br>

### See Also
[[Block Memo]]<br>
Settings: [[SET A through L]]<br>
