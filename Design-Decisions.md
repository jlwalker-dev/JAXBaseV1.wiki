JAXBase is meant to demonstrate how the XBase language should have evolved to meet the challenges of modern day needs. The design philosophy is based on the following principles.<br>

1. The system should be self-contained and have a bias towards open-source libraries applications whenever possible.<br>
2. The system should never require access to the internet, but if available, provide rich features supporting it.<br>
3. JAXBase should maintain the "anybody can do this" design philosophy that made dBase and VFP popular with novices and non-programmers.<br>
4. The language should no longer support MS-DOS legacy systems and last century language constructs that go against modern design templates.<br>
5. Version 1 should be 100% cross-platform compatible on both Windows and Linux. Version 2 should include the Apple, and Android operating systems.<br>
6. Finally: Simplicity, versatility, and striving for the reputation of "It just works".<br>

Unfortunately, it appears Version 1 will probably break principle #5 as it is written in C#.NET which does not appear to support Linux keyboard handling in a way consistent with Windows.  Thus, ON KEY LABEL may not work on Linux when Version 1.0 is released.  It was decided to keep the ON KEY LABEL command because it is a very important part of the language, and Version 2 is expected to be able to address this shortcoming.<br>

Dropping MS-DOS and legacy error handling commands was considered vital to force developers to embrace striving for the "It just works" reputation.<br>

Dropping the internal report and label rendering engine was also considered necessary to make it practical for cross-platform development, especially for handheld devices and Linux running without a graphical user interface.<br>

Forms should be able to display correctly in both graphic and text user interfaces with as few limitations as possible.<br>

While DBF tables will hold the expected 2GB of data, the database container was not supported because there are too many open-source data engines available that are very popular and work very well.  Thus, while you can develop a program without using a SQL backend, the power of SQL is only available if you use a backend SQL engine.  This design philosophy works very well with handheld devices.<br>

JAXBase should be designed to allow a developer to write code that works with SQL Server, MySQL, and PostgreSQL without worrying about syntax or design differences as long as ANSI SQL standards are followed, and table design limits the field types to JAXBase types.  Further, it should be possible for JAXBase to seamlessly work with any supported SQL engine as much as possible.<br>