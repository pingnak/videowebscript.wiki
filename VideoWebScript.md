#Video Web Script

This generates lists of playable video files that are compatible with a web browser.  Like the Jukebox player, it plays files sequentially or randomly.  I recommend MP4 format, because it's the only one that all of the major browsers play, at this time.

This operates purely on the folders and file names.  I don't delve into the metadata to harvest any details.  That makes it very quick.

If you want to make a 'play list', just copy (or symlink) a bunch of files to an empty folder, external hard disk or USB thumb, and run the tool on it.  You'll end up with a web interface that will play on anything with an HTML5-enough browser.

The [templates folder](https://github.com/pingnak/videowebscript/tree/master/AIR/templates) also contains a simpler version of the player, without the skinned controls, navigation, shuffle, or continuous play behavior.  The javascript is pretty simple.  Make it as hard or as easy, or as personalized as you like.

If you have a NAS box with an HTTP server, you can point it directly at this output, and have an intranet web site of video.  It's very lightweight.  The NAS only has to stream data, not convert it in realtime, like DLNA.  This works on phones and tablets and notebooks and 'Smart Enough' TVs with HTML5-enough browsers built in.  You don't have to install anything on any devices.  So your whole house could be 'hot' for playing your video collection, for anyone connected to your WiFi router.

As another example, if you network smart TVs in a venue, you could either stream content to them, or without a network, plug USB thumb drives into them, open up the page, randomly loop the tracks, and make the video full-screen.  Now you have an ad server that just runs on the TV set, all by its self.

Keep in mind, if you set this up on a server for the internet, or for public viewing, and you don't own the content, or otherwise have a license to distribute or present it, you could be in some legal trouble...

Otherwise, making your own personal 'youtube' just got real easy, except if it gets too popular, then scaling it up becomes an issue.

If you don't like a thumbnail that it chooses, just delete any thumbnail files with unacceptable frames, and the tool will pick something different, next time you run it.  It is noticeably better than the BASH script, which just picks a frame and uses with it, but obviously it can never be perfect.  Frames are picked from the 'middle' portion of the file, skipping regions that generally have titles/credits.  If you make a frame for yourself, name the jpeg file the same as the video, and put it where the video is, the tool won't overwrite it, and your image will appear in the player's index.

# What if your media is not MP4?

If you're used to doing things, one at a time, pecking in a graphical user interface (and most people only know how to do things this way), you probably believe this is *far too much work*.

It is a lot of work, but fortunately you can make the computer do virtually all of it.

Both VLC and Handbrake.fr have a 'batch mode' for doing mass conversions, offline.  They support basically anything that a DLNA server would serve, because they are built on top of the same libraries.

Google for 'Handbrake mass conversion' or 'VLC mass conversion'.  Pick your favorite 'howto'.  Or write a script, since there are shell user interfaces for both, too.

https://handbrake.fr/

http://www.videolan.org/vlc/index.html

It will take a long time, but this is the computer's time, not your own.

## Other Free, Open Source Tools You'll Probably Like

http://fixounet.free.fr/avidemux/

http://calibre-ebook.com/