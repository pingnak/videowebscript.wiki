#BASH Video Web UI Generator scripts

## Introduction

You like having pure, wizardly shell scripting power at your fingertips, and being able to modify things as you see fit, as you use them, and to fully automate things, with nothing between you and the console-scrolling love?  This is the version for you!

## Details

BASH is a shell script interpreter supported by Mac OSX and the various other UNIXes and LINUXes - usually by default.  If you are a Windows user, you're not necessarily out in the cold. there is always Cygwin or Win-BASH or various other GNU tools ports for windows.  It's possible the little script I have could be adapted to 'dir /s /b' and some of the token pasting iterators that 'CMD' supports, but... I don't feel motivated to.  If you're computer literate enough to use a shell script (or 'batch file'), you can read the script and port it yourself, or just install one of the aforementioned BASHes for Windows, to run this script, or run the AIR version.

There is a 'templates' sub-folder with the various HTML tidbits, scripts and CSS that the resulting web pages are created from.  Review the source, and have a look at the output index.html files, too.  You can customize it any which way, or use it as a 'guide' to make your own from scratch.  Basically all it does is paste the pieces together and do some word substitutions to insert titles and paths.  Once you've seen it and understood it, you'll know that you could make one.  It's simple.  The script is less than 200 lines long, and lots of it is comments.

This also uses the 'ffmpegthumbnailer' project to create thumbnail images.  You can modify the script to use other thumbnailers, or modify the script and templates, to remove the thumbnail images all together.  Basically, it grabs a frame from a ways in, in the video, and makes a little jpeg picture for the index, and names it the same as the original video file.  Most 'friendly' linuxes have it in the software library/store, and OSX users can install it with 'Homebrew'.  Windows users will probably find binaries for it 'hosted' with infectious, browser altering, malware installing 'setup' packages, all over the web, but they'd need 'unix tools' to run this, anyway.

https://code.google.com/p/ffmpegthumbnailer/

http://brew.sh/
