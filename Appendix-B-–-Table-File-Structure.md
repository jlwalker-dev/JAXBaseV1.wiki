**32-Bit DBF File Structure**<br>

Byte Offset | Description
-- | --
0 | File type: 0x01<br>FoxBASE: 0x02FoxBASE+/Dbase III plus, no memo: 0x2F<br>JAXBase, VarChar, Varbinary, Blob-enabled: 0X10<br>Visual FoxPro: 0x30<br>Visual FoxPro, autoincrement enabled: 0x31<br>Visual FoxPro, Varchar, Varbinary, or Blob-enabled: 0x42<br>dBASE IV SQL table files, no memo: 0x62<br>dBASE IV SQL system files, no memo: 0x82<br>FoxBASE+/dBASE III PLUS, with memo: 0x8A<br>dBASE IV with memo: 0xCA<br>dBASE IV SQL table files, with memo: 0xF4<br>FoxPro 2.x (or earlier) with memo: 0xFA
1 – 3 | Last update   (YYMMDD)
4 – 7 | Number of   records in file
8 – 9 | Position of   first data record
10 – 11 | Length of one   data record, including delete flag
12 – 27 | Reserved
28 | Table Flags<br>0x01   file has a structural .cdx<br>0x02   file has a Memo field<br>0x04   file is a database (.dbc)<br><br>This byte can  contain the sum of the above values. For example, the value 0x03 indicates the table has a structural .cdx and a Memo field.
29 | Code Page   Mark
30-31 | Reserved,   contains 0x00
32 – n | Field sub-records:   The number of fields determines the number of field sub-records. One field   sub-record exists for each field in the table.
n+1 | Header record   terminator (0x0D)
n+2 to n+264 | If a VFP   table, it may contain a backlink to a database container.  JAXBase can read tables associated with VFP   but will open the table as READONLY.<br>If a JAXBase table, then these bytes are reserved.

***

**32-Bit Field Record Structure**<br>

Byte Offset | Description
-- | --
0 - 10 | Field name padded with 0x00
11 | Field type:<br>    W - Blob<br>    C – Character / Character binary<br>    Y – Currency<br>    B – Double<br>    D – Date<br>    T – DateTime<br>    F – Float<br>    G – General<br>    I – Integer<br>    L – Logical<br>    M – Memo / Memo binary<br>   N – Numeric<br>    P – Picture<br>    Q - Varbinary<br>    V - Varchar / Varchar binary<br>   Z - Zone Time Field<br>   0 – System Field<br>   1 – Null Tracking field
12 - 15 | Displacement of field in record
16 | Length of field in bytes
17 | Number of decimal places
18 | Field Flags:   0x01 System Column   0x02 Column can store null values   0x4 Binary column   0x0C Auto incrementing |  
 
19 - 22 | Value of autoincrement Next value  (Slated for Version 2)
23 | Value of autoincrement Step value  (Slated for Version 2)
24 - 31 | Reserved

***

32-Bit JAXBase Table Post-Header Section
(264 bytes in length)

Byte Offset | Description
-- | --
  0 -  19 | Registered Index Name #1
 20 -  39 | Registered Index Name #2
 40 -  59 | Registered Index Name #3
 60 -  79 | Registered Index Name #4
 80 -  99 | Registered Index Name #5
100 - 119 | Registered Index Name #6
120 - 129 | Registered Index Name #7
140 - 159 | Registered Index Name #8
160 - 179 | Registered Index Name #9
180 - 199 | Registered Index Name #10
200 - 219 | Registered Index Name #11
220 - 239 | Registered Index Name #12

<br>

### Note
Registered indexes must be in the same path as the DBF.<br>

Registered indexes are opened along with the DBF and will not close until the DBF is closed.<br>

You are allowed a maximum of 12 registered indexes.<br>

A registered index file name is always in the format _TABLENAME__**_INDEXNAME_**_.IDX_ with the _**INDEXNAME**_ part being stored as the registered index name containing a maximum of 20 alphanumeric characters which will make up part of a legal file name.<br>

By default, the first registered index is selected as the controlling index when the DBF is opened.<br>
