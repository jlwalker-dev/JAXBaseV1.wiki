The APP file is a 7z archive which holds the JXP, JXS, and other file structures separated by header and terminator bytes.<br>

<br>

### App header

Byte Positions | Byte Value | Description
 -- | -- | --
1   | 0xFFFF | Header bytes for next file
3   | 1 - 255 | Length of file name (0x00 - 0xFF)
4   | 1 - 4,294,967,295 | Length of file (0x0000 - 0xFFFF)
8   | Byte | File Type (see table below)
9   | ASCII Values | File Name
X   | Up to 4,294,967,295 bytes | File content
Y   | 16 bytes | MD5 Checksum

As an example, if there is a 10 byte text file named NUMB3RS that contains the values 0123456789, then the seven segments of the file will be stored in the APP as follows:

**0xFFFF 0x07 0x0000000A T NUMB3RS 0123456789 0X0MD5CHECKSUM00000000000000000000**

Segment | Description | Value
 -- | -- | --
1 | Header bytes | 0xFFFF
2 | Length of File Name | 0x07
3 | Length of File | 0x0000000A
4 | File Type | T
5 | File Name | NUMB3RS
6 | File Name | 0123456789
7 | Check Sum | 0X0MD5CHECKSUM00000000000000000000




