The Destroy event is used to close any tables or clear any objects from memory that may be left before a class is removed from memory.  Since JAXBase tends to require classes to be assigned to a variable, placed on a control in the class editor, or be defined as property in a control, there is typically little need to be concerned about memory leaks caused by errant objects.<br>

The most common use is to close any tables that were opened or created in the [[Load]] or [[Init]] events.<br>

Nearly every class in the JAXBase system has a destroy event.<br>

### See Also
[[Class Reference]]

