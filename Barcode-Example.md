2026-03-13 In testing
	
	*-------------------------------------------------------------------------
	* Barcode test program - allow the user to select symbology and put
	* in a value.
	*
	* Also allow the user to save and load a barcode image.  When loaded,
	* the value is updated with the text from the barcode.
	*
	* Set up the environment
	*-------------------------------------------------------------------------
	clear all
	close all
	set talk off
	set echo off
	set confirm on
	set safety off  
	
	*--------------------------------------
	* Create the form
	*--------------------------------------
	ofrm=createobject("form")
	with ofrm
	    .caption="Test Form for JAXBase"
	    .name="BCTest"
	    .width=500
	    .height=500
	    .minwidth=500
	    .minheight=500
	    .maxwidth=500
	    .maxheight=500
	    .backcolor=rgb(255,240,250)
	    .showwindow=2
	    .autocenter=.T.
	endwith 
	
