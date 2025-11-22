# FAQ

**Q: Does it run my 25-year-old VFP 6 app?**  
A: Probably not.  JAXBase is designed to force the XBase developer into good programming habits.  Gone is ON ERROR and other MS-DOS legacy commands.  Using JAXBase, you'll have a fully cross-platform* environment that takes advantage of modern programming capabilities while maintaining the ease of use that XBase users love.

**Q: Why not just use Wine + real VFP?**  
A: Because 64-bit, modern Windows 11, and no more 640 KB limits.  Further, why keep paying for Windows (time and again) when Linux has so much to offer?

**Q: Can I sell software built with this?**  
A: Yes – GNU General Public License version 2 (GPL-2.0).  However, be warned that Version 1, like most legacy XBase systems (VFP 9, DBase, etc) does not attempt to meet modern security standards.  Every effort will be made to make it a fully functional, object-oriented, production ready system, but in reality, it's being built as a proof of concept.  Version 2 will use either C++ or Rust and a cross-platform UI like Qt.

**Q: Will you ever support REPORTS/LABELS?**  
A: The short answer is yes.  The more nuanced answer is yes, but rendering will occur through an external application like LibreOffice.  There are no plans to ever put a report/label rendering engine into JAXBase.