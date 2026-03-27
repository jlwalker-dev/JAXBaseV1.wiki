The _ButtonToolTips_ property allows you to quickly assign tool tip text to the buttons of a control.  If a tooltip entry is blank, then the current _ToolTip_ is untouched, while an asterisk (*) for the tool tip causes the _ToolTip_ value to be cleared.<br>

Here is an example of assigning tool tips to buttons.<br>

	oCGroup=CreateObject("commandgroup")
	With oCGroup
	    .Name="cgpNav"
	    .ButtonLayout=1
	    .Height=40
	    .Width=350
	    .Spacing=2
	    .ButtonCount=4
	    .ButtonCaptions="Prev;Next;First;Last"
	    .ButtonToolTips="Move to previous record;Move to next record;Go to first record;Go to last record"
	EndWith
