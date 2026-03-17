The TabIndex property is a numerical value the indicates the order of natural [[keyboard navigation]].  Controls with TabStop=.F. are ignore, no matter what their TabIndex.<br>

Focus is automatically set to a control with a TabIndex of 0 when control enters the Form, Page, or Contanier holding that control. During initialization, if multiple controls have the same TabIndex, they are sorted and visited in visual tree/ZOrder.<br>

A TabIndex less than zero (0) is the same as TabStop=.F.<br>

Many visual controls support the TabStop property.<br>
[[Checkbox]], [[ComboBox]], [[CommandButton]], [[CommandGroup]], [[EditBox]], [[Form]], [[Grid]], [[Image]], [[ListBox]], [[OptionButton]], [[OptionGroup]], [[Spinner]], [[TextBox]]<br>

### See Also
[[Class Reference]]