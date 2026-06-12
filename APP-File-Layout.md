# Under Construction

The APP file holds the JXP, JXS, and other files referenced by a table of contents after the APP header.  Each table of contents entry is made up of seven fields for a total of 128 bytes each.<br>

<br>

### Table of Contents Record
***128 bytes***<br>

Segment | Bytes | Description
 -- | -- | --
1 | 2   | 0x0000 - 0xFFFF - entry number
2 | 4   | 0x00000001 - 0xFFFFFFFF -  Starting Position of file after TOC (1 to 4,294,967,295)
3 | 1   | File Type (see table below)
4 | 100 | File Name (1 to 100 ASCII bytes, right padded with 0x00)<br>File stem for supported types and full file name for type 0xFF (unsupported)<br>File path is not allowed.
5 | 4   | Up to 4,294,967,295 bytes - File content
6 | 16  | MD5 Checksum
7 | 1   | End of Line flag - 0x0D

As an example, if there is a 10 byte text file named NUMB3RS that contains the values 0123456789 and is the first entry in the TOC, then the seven segments of the file's table of contents record will be stored in the APP as follows:

**0x0000 0x07 0x00000000 T** ***NUMB3RS<93 bytes of 0x00>*** **0123456789 0x781E5E245D69B566979B86E28D23F2C7 0x0D**

Segment | Description | Value
 -- | -- | --
1 | Entry | 0x0000
2 | File Position | 0x00000000
3 | File Type | 0x54 - Text file
4 | File Name | NUMB3RS (0x00 right padded for an additional 93 bytes)
5 | Content   | 0123456789
6 | Checksum | 0x781E5E245D69B566979B86E28D23F2C7
7 | EOL Flag | 0x0D

<br>

### File Types
These lists represent the currently supported file extensions for each type.<br>

**JAXCode Files**<br>
Byte | Char | Description
 -- | -- | --
0x41 | A |APP (included App file)
0x42 | B |DBC (Future support for Database Containers)
0x43 | C |CDX (Future support for structured indexes)
0x44 | D |DBF (JAXBase Table)
0x44 | E |EXE (Future support for JAXBase exe)
0x46 | F |JXD (compiled class definition source file)
0x48 | H |H (include file)
0x49 | I |IDX (Index file)
0x4C | L |JXL (Future support for Library files)
0x4D | M |FPT (JAXBase Memo file)
0x4E | N |INI (INI Configuration)
0x50 | P |JXP (compile PRG)
0x51 | Q |JXQ (compiled Query file)
0x53 | S |JXS (form file)
0x54 | T |TXT (text file)
0x56 | V |JXV (class library)
0x57 | W |JXW (compiled View file)
0xFF |  |Unknown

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

