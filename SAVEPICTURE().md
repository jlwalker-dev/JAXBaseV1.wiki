SAVEPICTURE(oPicture, cFileName [,nType])


Status
Slated for Version 0.6

Remarks
Saves a picture from a JAXBase picture class object.

Parameters
oPicture
JAXBase picture class object.

cFileName
Character expression holding a valid filename.

nType
Indicates in what format to save the picture based on the following table.

Value | Picture Type
-- | --
0 or omitted | BMP
1 | JPG
2 | PNG

Return Value
Logical

Note
SAVEPICTURE() returns a logical true (.T.) value upon successful completion, otherwise an error is generated indicating the problem.

See Also
LOADPICTURE() Function
SET SAFETY Command

