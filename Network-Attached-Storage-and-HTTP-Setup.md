# Introduction

So, you may be asking, "Why use this?  I have DLNA/UPnP!"

First off, this in no way disables DLNA.  You can still use DLNA *and* be able to access the content with most web browsers.  This just gives you another way to do it.

Once you've seen how fast and stable it is on a web browser, you will hate DLNA even more, for many very good reasons.

The main requirement is, your movies should be MP4, and your music should be MP3 and your photos should be JPEG.  Those are the formats that are most 'universal' in the never-ending browser wars.

See 'What if your media is not MP4?', below.

DLNA does realtime translations of your media, to 'match' whatever device it's playing on.  This is great for embedded devices, like game consoles, but requires the installation and configuration of software on all other devices... the kinds that already have a modern web browser on them.

Also, to support HD content on DLNA like this, you need the *more expensive* NAS box, with the faster CPU.  If you just serve the content as already-baked web content, you could do that computationally expensive conversion to MP4 with a script, on your own time, offline, *and do it right*.  The NAS doesn't have to work very hard at all, and unlike DLNA, won't cut corners on quality.

If you already use DLNA, then somewhere on your drive, are all of your movies/songs/etc. that DLNA serves.  If it's already MP4 format, you can simply drop a symbolic link (most NAS systems are Linux) to your media library into one of the folders that your NAS's web server uses, to serve content by default.  DONE!

    ln -s /volume1/media media

On a web client type this into the address bar...

    http://myNASnameorIP/media

A 'symbolic link' is basically a reference to a folder or file, that makes it look to the OS like it is *here*, but it's just pointing at the original, *over there*.  So you don't have to make a multi-terabyte copy of media content, to have it appear in your 'web' folder.

Most DLNA servers truly punish you for adding anything to your media folders.  They'll kill the performance of the box *for days* while it re-indexes.  This is extra true for Synology boxes.  They go out of their way to open each and every file, scan metadata, etc., look for thumbnails, etc., in case you named 'Baby First Step.mp4' something like 'DOSDERP9.MP4', because your brain is stuck in the toy computer age of the 1980s.  Grow up and give your files and folders a descriptive name.

# What if your media is not MP4?

If you're used to doing things, one at a time, pecking in a graphical user interface (and most people only know how to do things this way), you probably believe this is *far too much work*.

It is a lot of work, but fortunately you can make the computer do virtually all of it.

Both VLC and Handbrake.fr have a 'batch mode' for doing mass conversions, offline.  They support basically anything that a DLNA server would serve, because they are built on top of the same libraries.

Google for 'Handbrake mass conversion' or 'VLC mass conversion'.  Pick your favorite 'howto'.  Or write a script, since there are shell user interfaces for both, too.

http://www.videolan.org/vlc/index.html

https://handbrake.fr/

It will take a long time, but this is the computer's time, not your own.

# Synology DiskStation: This supports any of them; any 'HD' or '4K' or whatever.

No matter how weak or old your DiskStation is.  This will work, assuming your network (WiFi/LAN) is up to the task.

Log into the big, friendly web UI, that looks and acts like a computer desktop.

Go to 'Web Services' in the Control Panel.  What you want to click is right at the top, 'Enable Web Station'

Your DiskStation will make a 'web' root share.  Give your own account (read/write) access to it, in Control Panel -> User.  You should now be able to copy files to/from and modify them in that 'share', when logged in.  Everyone else will only be able to access the intranet web site.

From here, you can either edit the index.html directly, or drop symbolic link(s) to your media folder with the 'index.html' in them, and navigate to them with the browser's address bar, then make internet shortcuts. 

Wherever you see 'myNASnameorIP', from now on, that's the IP of your NAS, or whatever you named it, through whatever method.  I do highly recommend a fixed IP address be assigned to your NAS, either in its own configuration, or with your router, assuming a router with advanced enough configuration options to tell the DHCP server to 'reserve' IP addresses for devices.

You can't make the symbolic link outside of the NAS box.  Even if you're running Linux, the 'link' you make will be relative to your client computer's paths and assumption, not the NAS Box's internal assumptions about path.

If you want to make a symbolic link, FileStation will let you down.  You'll have to go into Control Panel -> Terminal & SMTP, and enable SSH.  From a shell with ssh available to it, you can type...

    ssh username@myNASnameorIP

It should prompt for your password (same as for other shares).  Now navigate to your 'web' folder.  For me that was /volume1/web.  Find where your media folder(s) is/are.  

    ln -s /path/to/media media

    ls -l media

When you type 'ls -l', that should show the contents of that 'media' folder.

By default, the old DLNA server was looking for things in 'volume1/music' and 'volume1/video', so if you're in that mode...

    ln -s /volume1/movies movies

    ln -s /volume1/music music

    ls -l movies

    ls -l music

Windows users should install [PuTTY](http://www.openssh.com/windows.html), to get ssh.

To open the root 'index.html', which you can edit and drop links relative to your symbolic links, if you like...
    http://myNASnameorIP/

If all of your stuff is under one folder, or you put an index.html into a symbolic link named 'media' there...
    http://myNASnameorIP/media

If all of you made several symbolic links...
    http://myNASnameorIP/video
    http://myNASnameorIP/audio
    http://myNASnameorIP/photos

A couple of versions of 'tutorial' for setting up web sites with Synology boxes...  

https://www.synology.com/en-global/knowledgebase/tutorials/480

http://forum.synology.com/wiki/index.php/How_to_Host_a_Website_with_the_Synology_Server

You can google around for more examples/howtos.

Once you're happy with what you have, you can disable the SSH shell, if you aren't going to use it very often.  The more things you leave 'on', the more potential security issues you create.

# WD My Cloud / WD My Cloud EX2/EX4

It appears to be possible to run apps with a Western Digital My Cloud EX2/EX4, and even configure other models, that support SSH.

Windows users should install [PuTTY](http://www.openssh.com/windows.html), to get ssh.  Everyone else probably has it, by default.

Google: WD My Cloud web server

There are various people who claim to have done this successfully with their devices.  

It's just a bit 'more complicated'.

I don't have a 'My Cloud' device, so I can't verify or give step-by-step instructions.

# Other NAS

Overall, the process should be pretty similar for or OpenNAS, or any other NAS capable of serving web content (like the 'web interface' through their configuration page).  If you can see your own html page on any other NAS, it can probably serve this web content without much trouble.
