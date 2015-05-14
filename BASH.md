#BASH Video & Jukebox Web UI Generator scripts

## Introduction

You like having pure, wizardly shell scripting power at your fingertips, and being able to modify things as you see fit, as you use them, and to fully automate things, with nothing between you and the console-scrolling love?  This is the version for you!

Like the AIR version, if you use the thumbnailer, the first run will take a while, as it ends up thumbnailing everything.  Subsequent runs will be quicker, as it doesn't re-do that work.  Also the script is less picky about the thumbnailer output.  If you end up with black frames or blurs or views of an empty room for thumbnails, simply delete the file and re-run the script.  It will replace the missing file with another random frame.

## Setup

This is the de-facto Linux version, since Adobe killed support for Linux+AIR.  You'll need the jukeboxscript.sh and videowebscript.sh parked somewhere where they'll turn up in your path.  Then copy the templates folder into the same folder as the scripts.  You can pull down the more elaborate templates from the templates folder, too.  

For Ubuntu/Mint/Debian:
    sudo apt-get install ffmpegthumbnailer

For OS X + [Homebrew](http://brew.sh/):
    brew install ffmpegthumbnailer

## Details

## videowebscript.sh vs videowebscript.py

I rewrote it in Python.  Why?  Because I could.  Well, actually I rewrote it in Python, even though I didn't know Python.  Mostly this was a function of all of the crazy things I did and dependencies I added, to make the script work... sort of.  If a python script just requires 'python', then there's only one big, fat dependency to install, to make the script work, rather than... lots.  The Python script should work under Windows, with a Python interpreter installed, in your path, etc.  If you wanted to run the script on your NAS box, then getting python to work is your main concern.

    python videowebscript.py /path/to/videos

    python jukeboxscript.py /path/to/audio

### 'For Dummies'

BASH is a shell script interpreter supported by Mac OSX and the various other UNIXes and LINUXes - usually by default.  If you are a Windows user, you're not necessarily out in the cold. there is always Cygwin or Win-BASH or various other GNU tools ports for windows.  It's possible the little script I have could be adapted to 'dir /s /b' and some of the token pasting iterators that 'CMD' supports, but... I don't feel motivated to.  If you're computer literate enough to use a shell script (or 'batch file'), you can read the script and port it yourself, or just install one of the aforementioned BASHes for Windows, to run this script, or run the AIR version.  Doing things with POSIX-compliant tools is a hateful mess under Windows.

### Templates/Skinning

There is a 'templates' sub-folder with the two 'standard' html templates, from which the pages are created from.  Review the source, and have a look at the output html files, too.  You can customize it any which way, or use it as a 'guide' to make your own from scratch.  Basically all it does is paste the pieces together and do some word substitutions to insert titles and paths.  Once you've seen it and understood it, you'll know that you could make one.  It's simple.  The script is less than 200 lines long, and lots of it is comments.

## Some Odds and Ends and Laziness On My Part

GNU find works a particular way, and I didn't feel like fighting with it.  So I generate both the index, and folder tree at the same time, and navigate with the index, rather than providing folder navigation in 'empty' folders, to reach folders with media in them.

The temporary files (tmp.txt, toc1.txt, toc2.txt, css.txt) are artifacts of not being able to make OS X 'named pipe' function (mkfifo) to work, and not being able to send $labels inside of `backquotes`.  It looks pretty simple, but I just got errors instead of results.  I'm sure there's a cleaner+faster way of doing it, but I didn't spend the time finding one.

The jukeboxscript.sh is nearly identical to videowebscript.sh, as are the AIR apps.  I should probably figure out some way to unify them, except the AIR apps' interface would become a bit icky... ickier... not good... whatever.  Same with passing more parameters to one kind of script.  

I escaped all of the file/regex/html issues.  It should work on titles with ampersands and asterisks and quotes and various other sketchy content in them.

The AIR version of VideoWebScript applies a dumb 'heuristic' to try to find frames with 'interesting' content, rather than blank frames, blurred frames, nothing frames.  It tries a few frames at random before it settles on a 'best', or a 'good enough'.  It does this by the size of the file, and obviously won't detect the lead character's face, or whatever.  It takes a little more time, but far less time reviewing for, and correcting those simple errors manually.  

If you don't like the thumbnail that it chose, just delete the thumbnail files with unacceptable frames, and the tool will pick something different, next time you run it.  It is noticeably better than the BASH script, which just picks a frame and uses with it, but obviously it can never be perfect.  Frames are picked from the 'middle' portion of the file, skipping regions that generally have titles/credits.  If you make a frame for yourself, name the jpeg file the same as the video, and put it where the video is, the tool won't overwrite it, and your image will appear in the player's index.
