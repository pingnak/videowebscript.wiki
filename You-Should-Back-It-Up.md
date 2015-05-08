#Back Up Your Media

A little editorializing, here.

Eventually, a media collection ends up representing a lot of work.  Be it from ripping your own preciously purchased DVDs, that you keep as 'receipts' for having that media, to play only on your own network, and never share... or from downloading 1001 torrents (you *pirate scum*), or just all of your music accumulated since the 1980s.  Or perhaps it's home videos and digital/scanned family photos, and such, that, as it turns out, only you have a copy of, because you're the 'geek'.

It certainly bespeaks the importance of exchanging home video and photo libraries with each other, routinely.  If only so if one person's house burns down, the rest of the family have a copy of 'baby's first step', if not the regrettable copy of 'baby's first mug shot'.

External USB hard disks with terabytes of storage are... downright cheap.  Once in a while, plug one in, and do an incremental backup of what you have got.  Google rsync or xcopy, for examples, though there are many 'friendly GUI tools' that do it.  

The central details of making a backup are that the files are stored *in the clear*.  In other words, if you have a file named 'media/Home Videos/Johnny's First Step.mp4', on the backup, there should be a path containing 'media/Home Videos/Johnny's First Step.mp4', on that backup, that plays.  Many kinds of consumer backup software and devices make it very difficult, or even impossible to restore your files without the original software.  Maybe even the same version of it.  Don't get caught in that trap.  

The other detail about backup drives is the disk format.  If you are a Windows guy, who uses Windows, and nothing but Windows, then go ahead and format it with some latter day NFTS, but don't be surprised if you format it with Windows 8.1, and it won't open on Windows XP.  Same for Mac/Mac/Mac, use the native format.  If you are more flexible, then probably use a Linux format, even if you have to run it in a VM.  The EXT2/3/4 file system supports upper/lower case file names correctly, and you can always make a Linux VM to read it.  Linux will also mount and read/write NTFS/OS X/etc. formats.  Otherwise, the closest thing is 'FAT', with 'MBR' file allocation table.  Everything will read and write this (even set top boxes and some game consoles will read it), but you're limited to 2TB of storage on a drive, overall, and 4GB for any individual file size.  Soon, even SD media will go beyond these limits.  If you format FAT, with some other file allocation table format, most things won't read it, and OS X will read it, but won't write it.

Yes, you can have a handy web interface on the backup copy, too.

The day your hard drive starts making 'funny sounds' is probably a day too late.  It's somewhat more likely to turn into a *nearly useless* brick, out of the blue, than to show ANY signs of imminent failure.

Of course it's not *completely useless*!  It could be used as a doorstop or paperweight, or coffee table conversation piece about that neat media library and all of your family photos and videos and work, that you lost.  It's not just e-waste.  Reuse before recycle, and all of that.  It can even be 'art'!  

No, if the drive won't even spin up, your geeky friend probably can't recover much of anything, or anything at all.  It's too late.  Even if you spend thousands on 'data recovery', you may be *extremely disappointed* in the results.

Or, just invest in an external hard disk drive, make a copy of all you hold dear, and put it away somewhere safe... long before you're *worried* about losing your precious family memories, or your 'radical anime collection', or your school digital photography project, due tomorrow, or your old source code and photoshop files, or whatever else it is.  Once you have it backed up, *you'll never worry*.

It's just like insurance.  Be sure to renew that backup routinely, or it won't help much, when you need it.

You keep your backup offline, because it isn't putting wear & tear on the disk every day.  If that weren't enough, past 'ransomware' attacks that encrypt your files and demand a payment for the key have happened.  Such an attack would also encrypt your backups, if you're dumb enough to leave them plugged in and mounted.  Also, if you do get struck by such an attack, don't just plug the backup right into the infected computer, to get your files back....

Hey!  Maybe you have a RAID storage system in NAS.  Well, good for you.  I've actually heard people adamantly insist that they don't need to back that 8TB of data up at all, because 'redundancy'.  I sure hope it isn't striped (RAID 0), spanned or JBOD.  Though at least with JBOD, you will only lose one drive's worth of data, not *all of it*.  There's no redundancy offered by any of those modes.  Only multiplied opportunities for you to lose data.  

With RAID, where the 'R' is for 'Redundant', with two drives, you'll lose half your storage for redundancy (RAID 1).  1/3 or 1/4 your potential storage, if you have three or four drives, with RAID 5.  With four drives, you can lose half the storage to RAID 10, but be twice as fast.  The important detail here is, if you have 8TB worth of drives, and 8TB worth of storage, then you have *no redundancy at all*.  Any one of the drives that fails will cause data loss.

Here are a few other things to consider, if you bought a RAID system.  If you bought it new, you probably bought all of the hard drives at the same time, of the same kind.  They probably all came from the same place, and represent the same manufacturing run.  Probably sequential serial numbers.  If there is a defect in one drive, to predispose it to failure, this same defect is probably in all of them.  Is it a 'real' RAID mode?  Great.  You can lose one hard drive, and it will stay up.  What if you lose one, and while you're out buying its replacement, the next one goes?  

There are more failure modes than losing a disk.  Maybe the RAID box its self dies, and in its 'death throes', it decides more than one drive is 'bad', and signs it that way, so a new box won't rebuild (even though it can reinitialize those disks... from scratch)?  Or the power supply blows, and lets your AC power (or lightning surge) straight through, and fries it all?  Or perhaps that ransomeware I just mentioned hits you?  The nice thing about NAS is *everyone* can be connected to it at the same time.  Of course, that's plenty of vectors to blow away files and folders from every 'write' privilege any user has.  Never mind disasters, like *dropping* the RAID, while moving it.  I sure hope you keep it near the floor when it runs, inside something that won't tip over, in case of an earthquake.  Perhaps just an everyday flood or fire?  Now you have two problems.  Keep it near the floor, not to fall... or keep it up high, not to be flooded.  Maybe secure it with velcro straps?  Fire will get it, either way.

Not least the dumb little errors, like deleting a file or folder that you shouldn't have, and not noticing before the 'Recycler' has emptied... is that even enabled on your NAS?  Perhaps you made an edit that you didn't mean to, before saving that very important file?  You can sabotage yourself in all kinds of insidious way when you work long hours.

Backups will save your bacon, and do so routinely, in ways you can't even imagine, until they happen.  

**It WILL happen**.  It can either happen, and you already have a backup, so you hardly even notice the relatively minor inconvenience of restoring... or it will happen and then you will learn a valuable life lesson, *the hard way*, when you discover just how irreplaceable some of your data and work actually was.
