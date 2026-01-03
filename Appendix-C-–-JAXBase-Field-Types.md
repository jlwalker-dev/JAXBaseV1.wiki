**32-Bit Field Types**

<b>Code | <b>Data Type | <b>Description
-- | -- | --
<b><i>B | Double |  
<b><i>C | Character |  
<b><i>D | Date Only |  
<b><i>F | Float |  
<b><i>G | General | Binary memo field, used to hold data that will not be subject to codepage translation, may hold optional metadata
<b><i>I | Integer |  
<b><i>J | JAX Text Field* | Proposed fixed length text field made up of 1 to 254 blocks of 128 bytes for a maximum of 32,512 bytes in length.
<b><i>L | Logical |  
<b><i>M | Memo |  
<b><i>N | Numeric |  
<b><i>Q | Binary Varchar | Max of 254 bytes in the 32-bit version.
<b><i>T | DateTime |  
<b><i>V | Varchar | Max of 254 bytes in the 32-bit version
<b><i>R | Unsigned Long* | 8 Byte binary value supporting unsigned long values.
<b><i>S | Signed Long* | 8 Byte binary value supporting signed long values.
<b><i>W | Blob | Pure binary memo field, used to hold data that will not be subject to codepage translation
<b><i>Y | Currency |  
<b><i>Z | DateTimeZone* | Holds a date time value along with Time Zone


<br>* Not available before Version 2.0
