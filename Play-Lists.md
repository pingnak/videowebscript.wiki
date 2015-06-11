Play lists help you organize your media, according to your own preferences.  While there are various holy wars about what constitutes 'Pop' or 'Easy Listening' or 'Alternative', many songs and movies represent multiple genres.  So it may not matter so much to you if it's 'Country' or 'Punk', if it's just a song you like to hear.  Similarly with videos, it may be 'Science Fiction', 'Fantasy', 'Comedy' and 'Horror' all at the same time, but other people lump them together in their own ways.  Instead of keeping multiple copies of media files in different folders, a play list allows you to keep references in a file, *indexing* them to the content of other folders.

If you copy some play list files into the directory structure that you ran this on, it will generate Play List pages for them, in whatever folders that they appear in.

Some examples of play list types... there are many, and many deprecated ones, and I have by no means tested against all of them.  There are probably more I didn't find when I googled around for them, and more being invented every year by the 'not invented here' crowd.

.asx, .aimppl, .bio, .fpl, .kpl, .m3u, .m3u8, .pla, .plc, .pls, .plist, .smil, .txt, .vlc, .wpl, .xml, .xpl, .xspf, .zpl

I do something a bit 'evil' with the imported play list data.  I take the media files we found in the folders we scanned, and scan the entire play list file as text, to check for names that exist.  This means that even if the play list was made on a different computer, with different paths, it will work, so long as many of the identically named media files exist in the folders we scanned.  This means almost any format that stores a play list 'in the clear' (not compressed/encrypted) can be imported.  It also means that if you have two or more identically named files, there can be confusion.  As inefficient as this sounds, it's very quick.

So, wherever an odd XML file format buries the bodies, this should recursively find them and dig them up.  If it's a 'text' format, like m3u, one of those lines will usually have '/path/path/path/file name.mp3' (or the like) in it.  Then I just compare it to the known list of files, surrounded by '/' and '.', and if it matches, I add it to the player page that is being generated, and add that page to the play list.

Anything you can export from iTunes will work, though I recommend using 'm3u' or 'm3u8' (unicode), which are far easier to edit in a text editor.  These are basically a list of file names, with *optional* '# comment' lines containing details about them that were either extracted from the metadata, or databased within the software that was managing them.

To make such a play list from scratch, you can go into any old folder with your shell, and run this...

    find . -name '*.mp3' > myplaylist.m3u

... or this, if you run Windows...

    dir /s /b *.mp3 > myplaylist.m3u

... then open it up with any text editor and remove the files that you don't want in the list, or paste files in that you do want.

## Text Editors

Once you have a list of files, then it's a simple matter to open the file in a [plain text editor](http://en.wikipedia.org/wiki/List_of_text_editors), and remove what you don't want in the list, or add or paste in files that you do want.  Keep in mind that while my play list import is ridiculously forgiving, other software may be much more picky, and may not 'recognize' a hand-made play list over the smallest of 'errors'.

For Windows, the default text editor would be 'Notepad'.  For OS X, that's 'TextEdit' or Vim.  For various flavors of Linux, that's according to what the packagers personally liked.  Or whatever [plain text editor](http://en.wikipedia.org/wiki/List_of_text_editors) you like.  While it's not *crucial* to save as plain text for my purposes, for other apps, saving 'rich text' or 'HTML' will cause them to choke on those files.  A word processor that saves zipped XML, or proprietary binary format would be an example of something that won't work with my import, or anything else.  I personally use [jEdit](http://www.jedit.org/) and [Vim](http://www.vim.org/), because they run on *everything*.  Vim especially so.
