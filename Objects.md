The objects property is an array that holds the list of objects attached to the control.  Many controls will allow any visual and non-visual objects to be added.<br>

A non-visual class with visual elements cannot display those elements.<br>

A visual class, like Form or Container can hold non-visual elements, but they cannot be displayed.<br>

Some classes, like [[Toolbar]], [[CommandGroup]], [[Menu]], and [[OptionGroup]] can only have their associated classes added to them.<br>

You cannot directly alter the objects array except by using AddObject and Remove object.  Object in the array can be directly modified by using their name or accessing them from Objects as an array, such as:
	
	aa=Objects[1]
	

The classes that support the Objects array include:<br>
[[CommandGroup]], [[Container]], [[Form]], [[Menu]], [[MenuItem]], [[OptionGroup]], [[PageFrame]], [[Page]], [[ToolBar]]<br>


