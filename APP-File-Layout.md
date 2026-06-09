# Under Construction

The APP file is a 7z archive which holds the JXP, JXS, and other file structures separated by header and terminator bytes.  Each file is made up of eight segments.<br>

<br>

### App header
***100 bytes***<br>

Segment | Number of Bytes | Description
 -- | -- | --
1   | 2 | 0xFFFF - Header bytes for next file
3   | 4 | byte value 0x00000001 - 0xFFFFFFFF -  Length of file (1 - 4,294,967,295)
4   | 1 | byte value - File Type (see table below)
5   | 70 | File Name ( 1 - 70 ASCII bytes, zero right padded)<br>File stem for known types and full file name for type 0xFF (unknown)<br>File path is not allowed.
6   | 4 | Up to 4,294,967,295 bytes - File content
7   | 2 | 0x1A1A
8   | 16 | MD5 Checksum

As an example, if there is a 10 byte text file named NUMB3RS that contains the values 0123456789, then the seven segments of the file will be stored in the APP as follows:

**0xFFFF 0x07 0x0000000A T** ***NUMB3RS<63 bytes of 0x00>*** **0123456789 0x781E5E245D69B566979B86E28D23F2C7**

Segment | Description | Value
 -- | -- | --
1 | Header bytes | 0xFFFF
2 | Length of File Name | 0x07
3 | Length of File | 0x0000000A
4 | File Type | 0x54 - T (text)
5 | File Name | NUMB3RS (0x00 right padded for additional 63 bytes)
6 | Content   | 0123456789
7 | EOF Flag  | 0x1A1A
8 | Checksum | 0x781E5E245D69B566979B86E28D23F2C7

<br>

### File Types
These lists represent the currently supported file extensions for each type.<br>

**JAXCode Files**<br>

Byte | Description
 -- | --
0x44 | JXD (compiled class definition source file)
0x48 | H (include file)
0x51 | JXQ (compiled Query file)
0x53 | JXS (form file)
0x54 | TXT (text file)
0x56 | JXV (class library)
0x58 | JXP (compile PRG)
0x57 | JXW (compiled View file)
0xFF | Unknown

<br>

**Image Files**<br>

Byte | Extension
 -- |  --
0x30 | BMP
0x31 | GIF
0x32 | ICO
0x33 | JPG
0x34 | PNG
0x35 | SVG
0x3A | PDF
0x3B | CSV
0x3C | SDF

<br>

**Video Files**<br>

Byte | Extension
 -- | --
0x20 | MP4
0x21 | AVI
0x22 | MOV
0x23 | MPEG
0x24 | VOB
0x25 | WMV

<br>

**Audio Files**

Byte | Extension
 -- | --
0x11 | M4A
0x12 | AAC
0x13 | MP3
0x14 | WAV
0x15 | WMA

