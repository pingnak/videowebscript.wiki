#How to build it.

## Introduction

Look at all of that source code.  If you're feeling adventurous, then you can build it and modify it, yourself.  It should be pretty easy to modify the html templates, though I plan to make that 'easier' in the near future.

## Building the AIR Projects

The AIR source code can be built with Apache Ant, and some recent version of Adobe AIR SDK and ANT (both require a Java runtime environment).  Whatever AIR SDK is in your path, is what the ant script will use.

You will still need Adobe Flash CS5.5, or later to change my hideous little UI's appearance.

1. Install a recent JDK, not JRE (both for ANT, and for Flex SDK)

    http://www.oracle.com/technetwork/java/javase/downloads/index.html

2. Install Apache ANT 1.94, or above

    http://ant.apache.org/bindownload.cgi
    
3. Go to the ANT folder, run...

    ant -f setup.xml

This will download an appropriate version of AIR, and generate a self-signed key for your AIR application(s) in this project, and a 'configure.properties' with various paths all sorted out, to build these tools.

If you're feeling adventurous, just... 

    ant

... to configure and build all of the targets.  

Install Adobe AIR, to install and run .air files.  Otherwise it makes native installers with a copy of AIR embedded in them, so it's probably redundant.

    https://get.adobe.com/air/

The setup script will generate a self signed certificate for your AIR app, if you don't have one.  Once you've built your own, you'll probably encounter a problem, where the certificate doesn't match, so AIR won't install your app.  Just uninstall any previous versions, yourself, and you'll be able to install the new one, that you built, with your own certificate.

According to which version of the AIR SDK, you'll need to edit the second line of jukeboxscript-app.xml and videowebscript-app.xml and contactscript-app.xml (AIR SDK configuration), to match.  This isn't my fault.  Adobe just hates their developers almost as much as Apple does.

For AIR 14 SDK...

In each whatever-app.xml file...
<application xmlns="http://ns.adobe.com/air/application/14">

In each build.properties file...
app.fullplayerversion=14

I build mainly with ant and the AIR SDK, from the shell.  There are build settings in Flash CS5.5 FLA files that should also work, though some tinkering will be required, according to which Flex/AIR is embedded with your version of Flash.

Flex/Flash Builder and 'Eclipse' make me want to vomit.  I'm old fashioned, and prefer the command line tools, so we build with 'ant' and the free Flex 4.5 SDK (AIR 2.6).

Anyway, with Flash CC, just load it up and publish it.  Though initially created with Flash CS6, I decided to go back half a version (Flash CS5.5), because I don't have to pay monthly rent on it.  If you have a newer Flash, it will volunteer to 'upgrade', to make it more difficult for others to use older versions of Flash on the artwork.

You can build this project with any newer versions of AIR, but 2.6 turned out to be the last version that ever supported Linux.

The 'newer' setup.xml based build removes the problem of playing with a single, global set of paths and definitions for one SDK, and having to change it for older/newer projects.  

Anyway, the pretty UI on the generator (who am I kidding?) is made in Flash.  It generates a swf file, and the app embeds it in its self.  Note for 'iOS' AIR builds, such resources need to be put in a swc file and linked at compile time.  You'll need to poke around in your AIR settings to point it at your AIR certificate, and type your password in from your 'properties' file.

To debug outside of flash, what you need to do is launch 'fdb' in a terminal/cmd shell window, and type the 'run' command.  Then 'ant rundebug' in another window, in the project folder.  Then use fdb, which works sort of like gdb, except less conveniently.  For later versions of OS X, like Yosemite, you'll probably want to install the last 32 bit version of JDK, and edit the fdb and asdoc scripts to use it explicitly.

https://support.apple.com/kb/DL1572?locale=en_US

You may also try 'ant runtrace'.  This will run a debug build with trace output.  Windows users will need to install 'tail', from some 'GNU Tools' collection, or another (it's sort of like 'more', only better behaved, with more options for watching live output).  For most debugging, this is more than adequate.  Throw some traces in, 'ant runtrace', look at the output, and soon the problem is identified.