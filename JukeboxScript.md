#Jukebox Script

This generates lists of playable sound files that are compatible with a web browser.  It handles shuffling the audio nicely.  I recommend MP3, because that's the only one the most prevalent browsers all play.

This operates purely on the folders and file names.  I don't delve into the metadata to harvest track/artist/title/copyright/receipt/etc.  This makes it quick.

If like me, you're 'old school', you probably already have your audio all nicely organized in a deep folder structure with proper names, since 8.3 'DOS' names have been unnecessary for over 20 years for Windows, and were never necessary for POSIX compliant operating systems.  If your files are in some weird format, google 'mass tagger', to rename and move around and *convert* your titles automatically, if you like.  Even though I'm not a Windows fan, I recommend ['foobar2000'](http://www.foobar2000.org/) for that.

If you want to make a 'play list', just copy (or symbolically link) a bunch of files to an empty folder, and run the tool on it.  You'll end up with a web interface that will play on anything with an HTML5-enough browser.  If you want them played in a particular order, rename the files/links with a number on the front (01, 02, 03, etc.).  If you're prone to change your mind, try 010, 020, 030, and you can screw up, up to ten times, before you have to 'renumber' them.  If you're going to be all 'Disk Jockey' with it, for an event, rename the files to whatever time or occurrence, and put them in different folders.

The [templates folder](https://github.com/pingnak/videowebscript/tree/master/AIR/templates) also contains a simpler version of the player, without the navigation, shuffle, or continuous play behavior.  The javascript is pretty simple.  Make it as hard or as easy, or as personalized as you like.

So far, the intermingled html files have not interfered with any dedicated media players, like USB thumbs for car radios.  You can pull that out of the car and play them on any computer, without installing them into whatever greedy MP3 player is installed on there, and accidentally 'pirating' them.

If you have an HTTP server set up and point it to this, this will also allow any 'HTML5' browsers on anything else to play your music.  Even phones and tablets that are connected to your network.

Keep in mind, if you set this up on a server for the internet, and you don't own the content, or otherwise have a license to distribute it, you could be in some legal trouble...

## Play Lists

If you copy some exported play list files into the directory structure that you ran this on, it will generate player pages for them.

Just check 'Make Play Lists', and it will scan for any of these, when you run it...

    m3u|m3u8|m4u|bio|txt|xspf|xml|wpl|smil|plist|kpl

To make a play list from scratch, you can go into any old folder and run this...

    find . -name '*.mp3' > myplaylist.txt

... or this, if you run Windows...

    dir /s /b *.mp3 > myplaylist.txt

... then open it up with any text editor and remove the files you don't want in the list.  

I do something a bit 'evil' with the imported play list data.  I scan for things that look like paths to sound files, and build a list of them.  So, wherever an odd XML file format buries the bodies, this should recursively find them and dig them up.  If it's a 'text' format, like m3u, one of those lines will usually have 'file name.mp3' (or the like) on the end.  Then I just compare it to the known list of files, and if it matches, I add it to the player page that is being generated, and add that page to the index.

Most XML or m3u-like (lines of text) formats should work.  The '.txt' format from iTunes managed to be an exception, for being a tab-delimited spreadsheet format, with colons for file delimiters.  But you can export m3u or XML and it will work fine from iTunes, and most players support m3u, at least to export.

Because I cheated, and mine paths out of files, it doesn't actually care where the files are located in the tree of MP3 files.  It just locates one named the same thing as in the play list, for its self.  This may be a problem if you have several versions of something with the same name, in different folders, for instance.  Otherwise, I'd have to seriously deal with DOS paths and URIs, and actually pay attention to the format of what I'm reading.  Yuck.

On the plus side, wide play list compatibility, so it's a near certainty that you can use existing play lists with this, or at least find a format to export them to.

## Portable Play Lists

If you want to carry a play list off somewhere, you will probably want to copy the files to a piece of media.  I don't do that.  Once you have the files on something, you can run the tool on it, and generate your web based player(s) on it.  What the tool generates are reference-based play lists.  

Play lists tend to cross folder/file/organizational boundaries.  If you have a play list with 500 files in it, it's pretty likely some of the files won't be in a subset of the library that you are making 'portable'.  It will quietly ignore the missing files.  In other words, if you have a tree of...

    Music/Happy
    Music/Sad
    Music/Dunno

... and you run the tool on 'Sad', not 'Music', anything in Happy or Dunno will be excluded from any play lists that it finds in 'Sad'.

## Other Free, Open Source Tools You'll Probably Like

http://sourceforge.net/projects/audacity/

http://lame.sourceforge.net/

http://sox.sourceforge.net/

