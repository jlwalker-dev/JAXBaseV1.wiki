DISCONNECT()<br>

<br>

### Remarks
Drops the active connection.<br>

<br>

### Returns
Numeric - 0=success, -1 = connection level failure, -2 = system level failure

<br>

### Notes
When the connection is dropped, any active processes may be lost.<br>

If there is no active connection, -1 is returned and the appropriate error is logged in the AError array.<br>

<br>

### See Also
[[Connect]]<br>
<br>
[[SQL]] Class<br>