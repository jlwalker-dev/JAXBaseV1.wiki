The _ButtonPictures_ property allows you to quickly assign images to the buttons in the control group.  The names used can be filenames on disk or the registered image names in JAXBase.  If the picture name is blank, the current image is retained for that button.  If the picture name is an asterisk (*) then the existing picture is removed from that button.<br>

When an JAXBase APP is compiled, filenames of images in the picture clause are automatically converted to an image name if the pictures are included in the project file used to create the APP.<br>

Here is an example of using both methods.

	Register Image "c:\jax\graphics\icons\toolbar\controls\pointer.png"
	
	oTBar=CreateObject("toolbar")
	With oTBar
	    .Name="tbrMain"
	    .ButtonLayout=1
	    .Height=40
	    .Width=90
	    .Spacing=2
	    .ButtonCount=2
	    .ButtonPictures="pointer;c:\jax\graphics\icons\toolbar\controls\form"
	EndWith
