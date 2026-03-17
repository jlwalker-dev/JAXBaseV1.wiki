The anchor control determines how the visual class will resize and move when the parent visual container resizes.  The numeric values allowed are from 0 to 15 and represent:<br>

Value | Borders | Description
 -- | -- | --
0  | Top + Left | Anchors control to the top and left borders of the container and does not change the distance between the top and left borders. (Default)
1  | Top (absolute) | Anchors control to top border of container and does not change the distance between the top border
2  | Left (absolute) | Anchors control to left border of container and does not change the distance between the left border.
4  | Bottom (absolute) | Anchors control to bottom border of container and does not change the distance between the bottom border.
8  | Right (absolute) | Anchors control to right border of container and does not change the distance between the right border.
16  | Top (relative) | Anchors control to top border of container and maintains relative distance between the top border
32 | Left (relative) | Anchors control to left border of container and maintains relative distance between the left border.
64 | Bottom (relative) | Anchors control to bottom border of container and maintains relative distance between the bottom border.
128 | Right (relative) | Anchors control to right border of container and maintains relative distance between the right border.
256 | Horizontal (Fixed) | Anchors center of control relative to left and right borders but remains fixed in size
512  | Vertical (Fixed) | Anchors center of control relative to top and bottom borders but remains fixed in size.


The following table provides examples of common Anchor settings<br>

Control | Value |  Description  
 -- | -- | --
EditBox | 6 | The edit box will remain at its current top/left position and will stretch as the visual container's left and bottom borders move.
TextBox or EditBox |  10 | Resizes control horizontally as you resize it.
CommandButton  |  12 | Displays a set of two controls, for example, OK and Cancel, in the lower right corner.
CommandButton  |  128 and 32 |  Centers two left and right command buttons.
CommandButton  |  260 | Centers control on the bottom of a form.

Most visual controls support the Anchor property:<br>
[[Barcode]], [[Checkbox]], [[ComboBox]], [[CommandButton]], [[Container]], [[EditBox]], [[Grid]], [[Image]], [[Label]], [[Line]], [[ListBox]], [[Menu]] [[OptionButton]], [[PageFrame]], [[Shape]], [[Spinner]], [[TextBox]], [[ToolButton]], [[Video]]<br><br>

### See Also
[[Class Reference]]

