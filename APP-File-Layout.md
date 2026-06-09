# Under Construction

The APP file is a 7z archive which holds the JXP, JXS, and other file structures referenced by a table of contents after the APP header.  Each table of contents entry is made up of seven fields for a total of 128 bytes.<br>

<br>

### Table of Contents Record
***128 bytes***<br>

Segment | Bytes | Description
 -- | -- | --
1 | 2   | 0x0000 - 0xFFFF - entry number
2 | 4   | 0x00000001 - 0xFFFFFFFF -  Starting Position of file after TOC (1 to 4,294,967,295)
3 | 1   | File Type (see table below)
4 | 100 | File Name (1 to 70 ASCII bytes, right padded with 0x00)<br>File stem for supported types and full file name for type 0xFF (unsupported)<br>File path is not allowed.
5 | 4   | Up to 4,294,967,295 bytes - File content
6 | 16  | MD5 Checksum
7 | 1   | Terminator 0x0D

As an example, if there is a 10 byte text file named NUMB3RS that contains the values 0123456789, then the seven segments of the file will be stored in the APP as follows:

**0xFFFF 0x07 0x0000000A T** ***NUMB3RS<91 bytes of 0x00>*** **0123456789 0x781E5E245D69B566979B86E28D23F2C7**

Segment | Description | Value
 -- | -- | --
1 | Header bytes | 0xFFFF
2 | Length of File | 0x0000000A
3 | File Type | 0x54 - T (text)
4 | File Name | NUMB3RS (0x00 right padded for additional 91 bytes)
5 | Content   | 0123456789
6 | EOF Flag  | 0x1A1A
7 | Checksum | 0x781E5E245D69B566979B86E28D23F2C7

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

