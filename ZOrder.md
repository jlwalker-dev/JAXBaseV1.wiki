The ZOrder method is used to set visual precedent to visual controls.  When a visual control is added to a form or other container, the ZOrder is arranged in reverse order, so the first object has the lowest precedent and the last one has the highest precedent.  A visual object with a lower precedent will hide an object with a higher precedent if they both occupy the same space.  Most visual JAXBase classes support the ZOrder method.<br>

ZOrder pertains to levels.  The form that contains a container and pageframe is considered a separate level to the container and pageframe.  The container and pageframe are on the form level, while controls in the pageframe or container are at the next level up.  Moving the container and pageframe to the same space will cause the one with the higher ZOrder to go behind the other.<br>


Visual Classes supporting the ZOrder method include:<br>
[[Barcode]], [[Checkbox]], [[ComboBox]], [[CommandButton]], [[CommandGroup]], [[Container]], [[EditBox]], [[Form]], [[Grid]], [[Image]], [[Label]], [[Line]], [[ListBox]], [[OptionButton]], [[PageFrame]], [[Shape]], [[Spinner]], [[TextBox]], [[ToolBar]], [[Video]]<br><br>


### See Also
[[Class Reference]]