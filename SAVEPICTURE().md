SAVEPICTURE(oPicture, cFileName [,nType])<br>


### Remarks
Saves a picture from a JAXBase picture class object.<br><br>

### Parameters
**oPicture**<br>
JAXBase picture class object.<br>

**cFileName**<br>
Character expression holding a valid filename.<br>

**nType**<br>
Indicates in what format to save the picture based on the following table.

Value | Picture Type
-- | --
0 or omitted | BMP
1 | JPG
2 | PNG

<br>

### Return Value
Logical<br><br>

### Note
SAVEPICTURE() returns a logical true (.T.) value upon successful completion, otherwise an error is generated indicating the problem.<br><br>

### See Also
[[LOADPICTURE()]] Function<br>
[[SET SAFETY]] Command<br>

