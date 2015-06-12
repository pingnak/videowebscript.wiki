##Print

From the folder list, printing will print a list of all files and folders.  From a player list, it will print the files in the current folder.

While this seems like a pointless feature for a player, some people like browsing and marking up paper better.

Like 'Full Screen' mode, the Print functionality of various browsers is poorly standardized.  Some have hooks that allow me to configure the page for printing, before the 'Print' popup (IE, Firefox, Safari), then put the page back into a usable mode, if you use File->Print, or Ctrl+P (Cmd+P for OS X).  Some have these hooks... and they don't work right (Chrome).  Some have no such hooks.  So, to print anything you're likely to *want* as a printout, click on the 'Print' icon, like all of the other web sites that *had to* do it like this.

In short, without using the icon, Firefox (and derivatives), Safari and Internet Explorer will work if you invoke 'print'.  The rest... probably not.

The print icon is disabled from mobile browsers, because it's *worse* than being unimplemented.  There is no available test for determining whether window.print() will do anything but crash your page, without calling it and catching that.  It's always there.  It's always a function.  With iOS, calling it just crashes the page.  With others, it's a NOP.  Android appeared to work, and fall back to a PDF print.  

##Search

I'm thinking about a built-in search strategy.  Probably from the main folder list, tap a magnifying glass, put up an editable field, and while that is up, show all files/folders and then have it filter contents that don't match a regular search term, if present, until you exit that mode.

In the meantime, print to PDF to have something searchable, or right-click on the page and pick 'View Page Source Code', or whatever the wording is for your browser, and search that with Ctrl+F (or Cmd+F under OS X).