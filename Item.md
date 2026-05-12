### Collection Class Property

ITEM(nIndex | cKey)<br><br>

The _Item_ property is the primary way to access a specific member from a Collection object. While technically it is a method, it acts like an array or dictionary, depending on what is passed.  If a numeric value is passed, it attempts to access the nIndex element, acting like an array.  If a string is passed, it attempts to retrieve the collection element assigned that key.

Keys are unique and any attempt to duplicate one can potentially cause loss of data or raise an error.

### See Also
[[Collection]]<br>
[[Class Reference]]