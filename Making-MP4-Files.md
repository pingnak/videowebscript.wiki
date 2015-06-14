The instructions here are for people who personally own a mountain of DVD media, and want to play it from hard disk drives, like MP3 files, instead of having people *handling*, misplacing, disorganizing, borrowing and not returning, etc. your disks.  That seems like a lot of work, but it's not.

The short answer is '[handbrake.fr](https://handbrake.fr)'.  Almost any media file format you have can be made into MP4 format with this.  It supports queuing lots of encode jobs.  It even rips disks (but not *all disks*).  A few DVDs (especially Disney branded ones) have an extra layer of 'protection'.  You would need something else, like a commercial ripper to, to rip those.

Your media is your receipt for possessing that media.  You can back up your own digital content, just as you can rip your old CDs to a hard drive or iPod or phone, for your own personal use.  If you rip your media and then sell the original, or worse, *share it* over sneaker net, or even worse, rent it, rip it and return it, you're just as skeevy a pirate as any half-wit torrent user.  Just a lot less likely to be caught.  

OK, for those of you getting outraged over 'stealing', [watch this, and breathe slowly....](www.youtube.com/watch?v=IeTybKL1pM4)

Copying is not theft... but like laws against certain plants, certain things happening in the privacy of one's bedroom, etc., copying may be *illegal* in your particular jurisdiction.

The problem is, if you have 1001 DVDs that you've been accumulating since the 1990s, and a bunch of BDs from whenever those started, then however will you get them all backed up onto a hard disk?

However, ripping and transcoding a DVD/BD to MP4 at the same time is a very slow process.  Painfully slow.  The CPU is the bottleneck here, not the drives.  You can only encode one piece of media at a time.  Try to do more, and it just multiplies how long it takes.

What you can do is buy a three or four external USB DVD/BD drives for about $20 each, and rip several discs at the same time.  Probably about four rips (write), plus one encode (read) operation to a single hard disk is the maximum rips to any single hard disk drive, before you start getting slower rips.  It's best to keep the rips and encoded media on separate drives.  More on this, later.

There's a 'rip.sh' in the [tools_examples](https://github.com/pingnak/videowebscript/blob/master/tools_examples) folder, for OS/X, which will rip multiple drives at the same time, to an intermediate format.  Just keep re-invoking the script as you feed it more discs.  You can do this with certain commercial software, too.  Shop carefully and buy from a reputable and well reviewed source, or pay to install malware... your choice.

So basically, you rip and continue to rip DVDs, and add them to the Handbrake queue, as you go.  You can rip at least half a dozen DVDs in the time it takes to encode one MP4 file, but the encoding can all happen 'offline', so you don't have to be sitting at the computer, monitoring it like a Windows install.

t takes about 10~15 minutes to rip a DVD, and store it in an 'unencrypted' format (about 4~8GB, according to how many layers and how much crap is on it).  It can take up to an hour or two to encode an MP4 from that (about 1~1.5GB for DVD, 1.5~3GB for BD), according to how fast your computer is, but once it's a file taking up space on a hard disk drive with space for many, instead of taking up a physical DVD drive with space for one, it can just be added to a list, to encode, one at a time, even if it takes a week to work its way through that list.

Basically a multitasking thing to do while you browse the web, or whatever.  While you're swapping disks out of the drives, be sure to pick over the Handbrake encoding options.  There are often subtitles for the hearing impaired, other audio tracks, and subtitles for when characters are speaking in a foreign/alien language in an otherwise 'English Speaking' movie.

Bearing all of that in mind, it's best to keep the ripped intermediate files for a while.  You're probably not going to notice while you're ripping, but later when you're watching your movie off a hard disk, suddenly there's two hours of grunting monkeys where there were supposed to be subtitles.  If you keep the intermediate files, you will have all of the 'extra features', and be able to re-encode, without finding and digging up the original media again.  Or far more easily bulk re-encode if a much better encoder and/or video format becomes available and well-supported.

At the time of this writing, a 4TB NAS drive can be had for less than $200.  That can hold thousands of movies and music tracks, and serve them all to your home network.

## A minor suggestion for non-hoarders...

Once you have all of those DVDs ripped... you can save a lot of *physical* storage space by buying '[cake boxes](http://www.amazon.com/EMPTY-CAKE-SPINDLE-100-DISCS/dp/B0089Y6WPG)', and doing away with most of the cases.  A hundred CDs or DVDs in cases will take up a lot of shelf space.  A hundred discs in a cake box won't.  If it isn't a collector's edition super-magic whatever box that makes the media 'worth something', it's just a bunch of bulky plastic.  Maybe take the sleeves out of the cases and keep them in a box, along with a few dozen representative cases in good shape, in case you plan to lend them, or discover that you have the $500 edition of something, for whatever reason, and get greedy.  You'll still have the sleeve and disc and box to package it 'like new' again.  Otherwise, stack them up and store them away safely, because once they're on hard disk, and playing off your network, and backed up properly, you'll probably never dig the physical media out again.
