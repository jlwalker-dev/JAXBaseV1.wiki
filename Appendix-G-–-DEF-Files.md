A DEF file is like an H file in that it only contains definitions.  In this case, class definitions, written in pure JAXBase code, that will be used by JAXBase to create user defined class, such as forms and components during runtime.  <br>

A DEF file can contain any number of class definitions, which can be found by JAXBase by referencing those files using the SET DEFINITION TO command.<br>

Any code that is outside a class definition will generate an error during compilation.<br>
