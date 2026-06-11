A block memo field is similar to a normal memo field, except it is a fixed length and there is typically entry per record.<br>

A block memo is 1 to 254 blocks in length and the block length, by default, is 16 bytes in length (4,064 bytes total).  The field consumes 4 bytes in the table, just like a memo field, and until a value is placed into the memo field, a block is not written to the block memo file (.blk).<br>

When a block is written to the file, it's starting position is recorded in the field of the table.<br>

The block length is set at time of table creation and is controlled by the SET BLOCKLENGTH TO command.<br>

A table's block size cannot be altered after creation in version 1, however the **ChangeBlockMemo.prg** program in the _Tools_ folder can be used to copy an existing table to a new table using with a different block size.<br>

<br>

### See Also
[[Project files]]<br>
