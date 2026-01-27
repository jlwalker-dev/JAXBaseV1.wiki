Property | Type | ReadOnly | Description
 -- | -- | -- | --

ActiveControl | Object | Y | Returns an object reverence of which child object in the object array currently has focus.  If the object in question is a type that can contain other objects (pageframe, container, etc) then you need to check its ActiveControl property.  If .null. then no control is selected.

