This JAXBase program will create a simple code editor.
	
	* JAXBase program/script editor
	oFrm=CreateObject("form",[Name="myForm";AutoCenter=.T.;Width=640;Height=480;Caption="TextBox Demo";MinWidth=640;MinHeight=480])
	
	* Font Adjustments
	olbl=createobject("label",[Name="lblFont";caption="Font:";top=4;left=320;height=23;width=50])
	oFrm.AddObject(olbl)
	
	ocbo=createobject("combobox",[Name="cboFont";top=0;left=360;height=23;width=150;borderwidth=1])
	with ocbo
	    .additem("Courier New")
	    .additem("Ariel")
	    .additem("Times New Roman")
	    .writemethod("valid","thisform.prgEdit.FontName=this.text")
	endwith
	oFrm.AddObject(ocbo)
	
	
	olbl2=createobject("label",[Name="lblSize";caption="Size:";top=4;left=525;height=23;width=45])
	oFrm.AddObject(olbl2)
	
	ocbo2=createobject("combobox",[Name="cboSize";top=0;left=565;height=23;width=65;borderwidth=1])
	with ocbo2
	    .additem("10")
	    .additem("12")
	    .additem("14")
	    .additem("16")
	    .additem("20")
	    .additem("24")
	    .listindex=1
	    .writemethod("valid","thisform.prgEdit.FontSize=val(this.text)")
	endwith
	oFrm.AddObject(ocbo2)
	
	
	
	* Menu container
	omenu=createobject("menu",[Name="mnuMain";Top=2;Left=0;Height=23;Width=300])
	omenu.writemethod("mouseenter","this.setfocus")
	
	* Menu - File
	omitem=createobject("menuitem",[Caption="\<File";Name="mni_File"])
	
	* New
	octrl2=createobject("menuitem",[Caption="New";Name="msi_New";hotkey="CTRL+N"])
	octrl2.writemethod("click","ofrm.prgEdit.textcommand('CN')")
	omitem.AddObject(octrl2)
	
	octrl2=createobject("menuitem",[Caption="Open";Name="msi_New";hotkey="CTRL+O"])
	octrl2.writemethod("click","ofrm.prgEdit.textcommand('CO')")
	omitem.AddObject(octrl2)
	
	octrl2=createobject("menuitem",[Caption="Close";Name="msi_Close";hotkey="CTRL+Q"])
	octrl2.writemethod("click","ofrm.prgEdit.textcommand('CQ')")
	omitem.AddObject(octrl2)
	
	* Save
	octrl2=createobject("menuitem",[Caption="Save";Name="msi_Save";hotkey="CTRL+S"])
	octrl2.writemethod("click","ofrm.prgEdit.textcommand('CS')")
	omitem.AddObject(octrl2)
	
	* Save As
	octrl2=createobject("menuitem",[Caption="Save As";Name="msi_SaveAs"])
	octrl2.writemethod("click","ofrm.prgEdit.textcommand('SA')")
	omitem.AddObject(octrl2)
	
	* Exit
	octrl2=createobject("menuitem",[Caption="Exit";Name="msi_Exit";hotkey="ESC"])
	octrl2.writemethod("click","thisform.release")
	omitem.AddObject(octrl2)
	omenu.AddObject(omitem)
	
	
	* Menu - Edit
	omitem=createobject("menuitem",[Caption="\<Edit";Name="mni_Edit"])
	
	* Find
	octrl2=createobject("menuitem",[Caption="Find";Name="msi_Find";hotkey="CTRL+F"])
	octrl2.writemethod("click","ofrm.prgEdit.textcommand('CF')")
	omitem.AddObject(octrl2)
	
	* Find
	octrl2=createobject("menuitem",[Caption="Replace";Name="msi_Find";hotkey="CTRL+H"])
	octrl2.writemethod("click","ofrm.prgEdit.textcommand('CH')")
	omitem.AddObject(octrl2)
	
	* Copy
	octrl2=createobject("menuitem",[Caption="Copy";Name="msi_Copy";hotkey="CTRL+C"])
	octrl2.writemethod("click","ofrm.prgEdit.textcommand('CC')")
	omitem.AddObject(octrl2)
	
	* Cut
	octrl2=createobject("menuitem",[Caption="Cut";Name="msi_Cut";hotkey="CTRL+X"])
	octrl2.writemethod("click","ofrm.prgEdit.textcommand('CX')")
	omitem.AddObject(octrl2)
	
	* Paste
	octrl2=createobject("menuitem",[Caption="Paste";Name="msi_Paste";hotkey="CTRL+V"])
	octrl2.writemethod("click","ofrm.prgEdit.textcommand('CV')")
	omitem.AddObject(octrl2)
	
	* Undo
	octrl2=createobject("menuitem",[Caption="Undo";Name="msi_Undo";hotkey="CTRL+Z"])
	octrl2.writemethod("click","ofrm.prgEdit.textcommand('CZ')")
	omitem.AddObject(octrl2)
	
	* Redo
	octrl2=createobject("menuitem",[Caption="Redo";Name="msi_Redo";hotkey="CTRL+R"])
	octrl2.writemethod("click","ofrm.prgEdit.textcommand('CR')")
	omitem.AddObject(octrl2)
	omenu.AddObject(omitem)
	
	* Menu - Format
	omitem=createobject("menuitem",[Caption="F_ormat";Name="mni_Format"])
	
	* Indent
	octrl2=createobject("menuitem",[Caption="Indent";Name="msi_indent";hotkey="TAB"])
	octrl2.writemethod("click","ofrm.prgEdit.textcommand('TB')")
	omitem.AddObject(octrl2)
	
	* UnIndent
	octrl2=createobject("menuitem",[Caption="Unindent";Name="msi_outdent";hotkey="SHIFT+TAB"])
	octrl2.writemethod("click","ofrm.prgEdit.textcommand('ST')")
	omitem.AddObject(octrl2)
	
	* Comment
	octrl2=createobject("menuitem",[Caption="Comment";Name="msi_comment";hotkey="ALT+C"])
	octrl2.writemethod("click","ofrm.prgEdit.textcommand('AC')")
	omitem.AddObject(octrl2)
	
	* UnComment
	octrl2=createobject("menuitem",[Caption="Uncomment";Name="msi_uncomment";hotkey="ALT+U"])
	octrl2.writemethod("click","ofrm.prgEdit.textcommand('AU')")
	omitem.AddObject(octrl2)
	omenu.AddObject(omitem)
	
	oFrm.AddObject(oMenu)
	
	oTxt=CreateObject("codebox",[name="prgEdit";left=2;top=30;width=636;height=445;tabstop=.T.;tabindex=1;anchor=15])
	oFrm.AddObject(oTxt)
	
	oFrm.cboFont.listindex=1
	
	oFrm.Show
	oFrm.prgEdit.SetFocus
	Read Events 
