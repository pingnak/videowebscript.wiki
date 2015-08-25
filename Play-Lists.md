Play lists help you organize your media, according to your own preferences.  While there are various holy wars about what constitutes 'Pop' or 'Easy Listening' or 'Alternative', many songs and movies represent multiple genres.  So it may not matter so much to you if it's 'Alternative' or 'Punk', if it's just a song you like to hear.  Similarly with videos, it may be 'Science Fiction', 'Fantasy', 'Comedy' and 'Horror' all at the same time, but other people lump them together in their own ways.  Instead of keeping multiple copies of media files in different folders, or tinkering with messy metadata, a play list allows you to keep references in a file, *indexing* them to the content of other folders.

This works for both the audio and video scripts.

If you put some play list files into the directory structure that you ran this on, it will generate Play List pages for them, in whatever folders that they appear in.

Some examples of play list types... there are many, and many deprecated ones, and I have by no means tested against all of them.  There are probably more I didn't find when I googled around for them, and more being invented every year by the 'not invented here' crowd.

.asx, .aimppl, .bio, .fpl, .kpl, .m3u, .m3u8, .pla, .plc, .pls, .plist, .smil, .txt, .vlc, .wpl, .xml, .xpl, .xspf, .zpl

The scripts do something a bit 'evil' with the imported play list data.  I take the media files we found in the folders we scanned, and scan the entire play list file as text, to check for path-like names that exist.  What it recognizes as a 'title' are anything that starts with '/' or '\', and ends with a recognized file extension.  (For instance: /title.mp3).  This means that even if the play list was made on a different computer, with different paths, it will work, so long as many of the identically named media files exist in the folders we scanned.  This means almost any format that stores a play list 'in the clear' (not compressed/encrypted) can be imported.  It also means that if you have two or more identically named files, there can be confusion.  As inefficient as this sounds, it's very quick.

So, wherever an odd XML file format buries the bodies, this should recursively find them and dig them up.  If it's a 'text' format, like m3u, one of those lines will usually have '/path/path/path/file name.mp3' (or the like) in it.  Then I just compare it to the known list of files, surrounded by '/' and '.', and if it matches, I add it to the player page that is being generated, and add that page to the play list.

Anything you can export from iTunes will work, though I recommend using 'm3u' or 'm3u8' (unicode), which are far easier to edit in a text editor.  These are basically a list of file names, with *optional* '# comment' lines containing details about them that were either extracted from the metadata, or databased within the software that was managing them.

To make such a play list from scratch, you can go into any old folder with your shell, and run this...

    find . -name '*.mp3' > myplaylist.m3u

... or this, if you run Windows...

    dir /s /b *.mp3 > myplaylist.m3u

... then open it up with any text editor and remove the files that you don't want in the list, or paste files in that you do want.

## Text Editors

Once you have a list of files, then it's a simple matter to open the file in a [plain text editor](http://en.wikipedia.org/wiki/List_of_text_editors), and remove what you don't want in the list, or add or paste in files that you do want.  Keep in mind that while my play list import is ridiculously forgiving, other software may be much more picky, and may not 'recognize' a hand-made play list over the smallest of 'errors'.

For Windows, the default text editor would be 'Notepad'.  For OS X, that's 'TextEdit' or Vim.  For various flavors of Linux, that's according to what the packagers personally liked.  Or whatever [plain text editor](http://en.wikipedia.org/wiki/List_of_text_editors) you like.  While it's not *crucial* to save as plain text for my purposes, for other apps, saving 'rich text' or 'HTML' will cause them to choke on those files.  A word processor that saves zipped XML, or proprietary binary format would be an example of something that won't work with my import, or anything else.  I personally use [jEdit](http://www.jedit.org/) and [Vim](http://www.vim.org/), because they run on *everything*.  Vim especially so.

## Trouble-Shooting Play Lists

If you are creating a play list, it is crucial that the title name matches exactly.  Case does not matter.  If the title name does not match an existing file, it will not appear in the play list.

Make sure that each file name that appears in the list has a '/' or '\' preceding it, and has the file extension.  These are the criteria used by the play list importer to look for a match.

Watch out for single-quote (') and double quote (") versus [the fancy unicode alternatives](http://www.cl.cam.ac.uk/~mgk25/ucs/quotes.html).  It's almost impossible to see the difference, visually in a list, and with some fonts, it's impossible.

If you see the wrong file in your list, you probably have more than one file named the same thing in your library.  Differentiate it, such as with a movie, add the year.

If a visible title is unplayable, check the file name, its self.  The rules for what can and can not appear in a web URL are complex, not unicode-friendly, and implemented differently on different web servers and browsers and OS file systems.  It's very possible that renaming a file to be 'URL friendly' will fix it.

The .m3u and .m3u8 formats are the nearest ones to accepting plain text.  Precede comments with '#', to follow the conventions, but realistically whatever you edit by hand generally won't 'work' in other media players.  They expect to have absolute paths to the content, and are super picky about loading files.

Though the import will handle binary formats, if an imported play list type is compressed or otherwise encrypted, the importer won't work.  Run whatever made that play list, and export it as a text based format for best results.

## Tips and Tricks

Because the play lists don't care about absolute paths (other than a child of the parent folder that the scripts ran on), you can move around files in folders, make the library more hierarchical or flatten it, and the play lists will still point at the titles.  You don't have to 'hand edit' your existing play lists, unless you're adding new content to them, or changing your mind about how to organize things.

If you want to organize films (ones that you own!) with filmographies, wikipedia has lots of filmographies available, as tables.  The same goes for music and artists.  If you copy/paste that table into a file that the script recognizes as a 'play list', and then fix the titles up so that they match the '/' or '\' before, and add the extensions, as you rip more movies, they will appear automatically.  Remember, the script won't list movies that it does not find.  A lot of these movies will have different names than what your DVD/BD rip (from a DVD/BD that you own) had.  In some cases, you can import these tables into a spreadsheet as comma or tab separated text, to filter the file names out.  Unfortunately, the format/layout of these tables are not standardized at all.

Most text editors support some form of regular expression search and replace.  For instance, with regex search & replace enabled, replacing '^' with './' will put a leading path onto the start of each line.  Replacing '$' with '.mp4' will tack on '.mp4' file extensions to the end of each line.  Going much more into regex is literally down an endless rabbit hole.  Do a web search for 'regular expression', if you want a whole new hobby.  Properly composed, a regular expression can turn hours of error-prone hand editing into a few minutes of composing and testing, and one or more instant operations.

Some text editors (especially ones made for programmers) support 'column editing' or 'block editing'.  Google that, along with the name of your editor.  You mark out a vertical line or box with some combination of mouse and keys, and you can type or delete things along this line.

If you're going to do something on hundreds or thousands of files, I find the easiest way is to 

    find . -name '*.mp3' > scratch.sh

... or this, if you run Windows...

    dir /s /b *.mp3 > scratch.bat

Then edit all of the files you found into a list of simple invocations.  So if you wanted to turn 8,000 .m4a files into .mp3 files with lame, you could just tack the appropriate lame invocation onto the start of every line in the file, and run it as a script.  It's way easier than feeding files one at a time to some kind of 'easy' GUI, and a bit safer and quicker than coming up with a single line shell invocation that will do it all (which is also possible), since you can block edit/copy/paste and apply regex to blocks of text in any good text editor.  Once you master this trivial skill, you'll be able to give the computer hours of tasks to do, while you go do something else, and the differences between various operating systems and software versions will not matter to you.  Plus, you'll be a giant step closer to making your own, more complex scripts and understanding scripting in general, because you just made one.

## A few well established free tools to look at... 

http://sox.sourceforge.net/

http://www.imagemagick.org/script/index.php

http://lame.sourceforge.net/download.php

https://handbrake.fr/downloads.php

http://www.jedit.org/

Note that some 'web protection' plugins call out sourceforge.net projects as 'potentially bad', because of SourceForge's suicidal decision to put shitware into 'installers', but these projects haven't migrated elsewhere, yet.  If you want infinitely worse, try any other 'download' site for Windows, besides an open source project's home page.

For people who don't like dealing with such B.S., just use your Linux 'app store' or a tool like [http://brew.sh/](Homebrew) for OS X, to get them.
