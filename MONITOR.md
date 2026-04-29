### Remarks
The EMPTY class starts with no properties.  The EMPTY class is used as a basic object for storing information by various JAXBase commands and objects.<br>

<br><br>

### Properties

Property | Data Type | Read Only|  Description
-- | -- | -- | -- 
[[Class]] | Character | Y | Name of the class control is based upon
[[ClassID]] | Character | Y | ID assigned by JAXBase
[[ClassLibrary]] | Character | Y | Indicates if the class is part of a class library
[[Comment]] | Character |   | This property is not used by JAXBase and can hold string information for the application
[[Height]] | Numeric | Y | Height of the working area
[[Left]] | Numeric | Y | Leftmost position of the working area
[[Monitor]] | Numeric | | Monitor ID representing the screen area of a monitor
[[Name]] | Character |   | Name of object
[[Parent]] | Object | Y | Object to which the control is attached
[[ParentClass]] | Character | Y | Class of parent object
[[Tag]] | Character | | This property is not used by JAXBase and can hold string information for the application
[[Top]] | Numeric | Y | Topmost position of working area
[[Width]] | Numeric | Y | Width of working area

<br><br>

### Note
The MONITOR class represents a physical or virtual monitor attached to your computing environment which is managed by the operating system.<br>

The _monitor_ property can only be assigned a non-zero value once, and after that any new values are ignored.  Each monitor must have a unique integer value.

The Working Area of a Monitor may be smaller than the full size of client area, but represents the area that is not affected by notches or cutouts.<br>

If the operating system alters the number of available monitors, the following will happen:
  * If the number of monitors increases, the _Monitors array size will increase to match the number of monitors
  * If the number decreases, the _Monitors array size will decreas to match the number of monitors found<br>

<br><br>

### See Also
[[_MONITORS]] system variable<br>
[[_SCREEN]] system variable<br>
[[_JAX]] system variable<br>
[[SCREEN]] class<br>
[[Class Reference]]<br>
[[Class Reference ‐ Page 2]]<br>
[[Class Reference ‐ Page 3]]<br>
