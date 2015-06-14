# Re-skinning The Output

The JukeboxScript, VideoWebScript and ContactSheet scripts now support a simplified template format.  One html file for the index, and one html file for the player.

Copies of the built-in templates can be found in this folder...

https://github.com/pingnak/videowebscript/tree/master/templates

I include the default template, used in the app, and modified templates to demonstrate the basics of changing the generated web content's appearance/behavior, and the minimum that needs to be there, for it to work.

You can copy all of them, or 'default' and any other template to a folder, and point the tool at it, and it will use any templates that it finds there, and use its internal template for any that it does not.  The template.css file will be compiled into the others.

This is especially useful since most of the ongoing (though potentially unstable) improvements happen to the templates, which are the players.  So the latest, greatest 'build' can be just grabbing/updating the templates folder, and using the existing tools to load it.

# ALL_CAPS Things

Most of the odd things you see in the HTML templates are token pasted in by the script.  There are only a few that are *required* by the script, to be there.  So you could make an index that only has one list, not one and a box with a more compact list of just folders, but the definitions for what should have gone there still need to be made, if only an empty comment 'stand in'.  Something like TITLE_TEXT will have the folder name pasted in, wherever it appears.  Each ALL_CAPS thing in the various 'special' comments also gets content pasted in.  Paths and titles, mostly, and potentially some style attributes set by the script, to do things like indent folders.

## template.css

I broke the 'common' CSS out of the files into an external file that's baked in when the script is run.  So if you have some minor tweaks, like changing font, text size, color scheme, icons, etc., you can just point to a folder containing your own template.css, and the script tool will apply it.  You can make your own folder with just the CSS file, and recolor/re-icon the app trivially, without getting into the dirty old player code.

## video_template.html, audio_template.html

This is where you can do the real 'damage'.  Well, anything you break here is actually harmless.  If you don't like some of the controls, or layout, this is pretty easy to change, just by moving things around near the bottom of the file.  You can delete or comment out buttons, but then you'll have to find any references to them and clean them up, too.  The major browsers all provide debugging tools.  Google your browser's name and 'debugger' for details.  Simply edit things with a text editor (preferably one that does some syntax checking for Javascript), run the script on a subset of your collection, and test it.  

The index_template.html files have a common format.  It's just basically an empty version of the web page, without the file/folder list, with a few *special* comments.

    /*INSERT_CSS_HERE*/
    This is where the CSS file gets inserted into the file.

    <!--INDEX_FOLDER
    This is what the top-level folder entries are made from
    <div class='folder_entry' style='FOLDER_STYLE'>
        <a onclick="return media.BrowseFolder('FOLDER_ID');" title="Browse FOLDER_NAME" ><div class="folder_icon"></div>FOLDER_NAME</a>
    </div>
    -->

    <!--INDEX_PLAYLIST
    This is what the top-level play list entries are made from
    <div class='playlist_entry' style='FOLDER_STYLE'>
        <a onclick="return media.BrowseFolder('FOLDER_ID');" title="Browse Play List FOLDER_NAME" ><div class="playlist_icon"></div>FOLDER_NAME</a>
    </div>
    -->

    <!--INDEX_FILES_BEGIN
    This is the top of a list of playable media
    <div id="FOLDER_ID" class="folder_page" style='FOLDER_STYLE'>
        <div id='Playlist_shim'>&nbsp;<br/></div>
        <div class='title'>FOLDER_NAME</div>
    -->

    <!--INDEX_ITEM_THUMB
    This is a piece of media with a thumbnail
    <div class="index_entry" title="Play MEDIA_TITLE" path="MEDIA_PATH" style='MEDIA_STYLE' onclick="javascript: media.PlayMedia(this.getAttribute('path'),true); return false;"><a><img class="index_thumbnail" defer="MEDIA_IMAGE" />MEDIA_TITLE</a></div>
-->

    <!--INDEX_ITEM_NOTHUMB
    This is a piece of media without a thumbnail
    <div class="index_entry" title="Play MEDIA_TITLE" path="MEDIA_PATH" style='MEDIA_STYLE' onclick="javascript: media.PlayMedia(this.getAttribute('path'),true); return false;"><a>MEDIA_TITLE</a></div>
-->

    <!--INDEX_FILES_END
    This gets tacked onto the end of each media list
    </div>
    -->

    <!--INDEX_FOLDERS_HERE-->
    This is where the top level folders are placed

    <!--INDEX_FILES_HERE-->
    This is where the media lists are placed

## The 'Bad Choices' I Made

Baking the CSS into the html file and embedding icon imagery and relative paths was a choice.  I wanted the folders containing the media and player files to be able to be copied to other media (like from the big NAS to a little notebook drive), without re-invoking tools on it, and to minimize external dependencies, so the html could be used offline.

About half of the CSS comes from the template.css file, and the other half that is more about how the player's bits and pieces work is baked into the html file.

This was originally a BASH script.  It had some other shortcomings, like not indenting the little 'table of contents' tree, and not handling some file names rich in 'special' characters, the sort you'd find in regular expressions.  At one point, when I sucked all of the discreet sub-folder html files together into one, I had a bunch of invocations of regular expressions through 'Perl'.  I was made to realize that this was as bad as writing it in Perl, especially when running on NAS boxes, so after a bit of research, I rewrote those scripts in Python, and they work great.

The Adobe AIR apps came about because of lots of Flash work that had basically come to an end, when suddenly nobody wanted Flash apps anymore.  Even though it could write perfectly acceptable iOS and Android apps as well as desktop apps, nobody wanted to use it anymore.  Even when all they were doing was porting a complex Flash web app to iOS, (and *only* iOS), and doing so was just a few clicks away in the export settings, but they demanded it exclusively in HTML5... to only run under iOS.  Stupidest, most indefensible possible decision-making, but that's in the past.

If you re-skin the files, or just want to minimally replace my 'programmer art', then look up 'data URI' in the various kinds of web documentation.  There are gnu tools, like 'base64', and online web tools, as well.  

There is a nice 'optimize.sh' tool in the templates/artwork/wireframe folder that bakes the pngs into just what is needed in the .css file, with base64 and some other nonsense.  You can load and edit the Flash file and 'Export Movie'->'PNG Sequence', to re-make the PNG files.  Seriously, if you are running Windows, it would be easier to download [Virtualbox](https://www.virtualbox.org/) and a Linux ISO, than to do that in any Windows shell, or just get it into base64 format however you like, and copy/paste the content just right.

For a Debian/Ubuntu/Mint Linux, you'll want these...

sudo apt-get install pngquant optipng

For OS X, with [Homebrew](http://brew.sh)...

brew install pngquant optipng

The pnquant tool is a nice way to turn 24 bit PNGs into smaller, 1,2,4,8 bit pngs.  The optipng tool strips any metadata and tries a bunch of different ways to compress a PNG better, and leaves you with the smallest files it can.

http://en.wikipedia.org/wiki/Data_URI_scheme

Putting the thumbnail files with the videos, well, that was a choice, too.  It was originally to be 'compatible' with a particular, persnickety DLNA server that I no long use, but doing it this way makes it much easier to move or delete video AND thumbnail together.  It's hard-coded that way in the tools, but is easy to change, too.  I provide the means within these tools to remove these files, or just 'sort' the columns in your file browser by 'type', and they should all clump together to copy/remove them, easily.

If your media files have metadata, well, I don't care.  These tools only go by the file names and paths.  I chose speed over thoroughness, when indexing them.  Opening each and every one to read the metadata would take as much time as generating all of the thumbnails... each time I indexed them.  Just like many peanut-brained NAS boxes and Wifi routers try to do to every file, every time you change or add a file.  I personally keep my media files named by their titles, in folders for kinds of titles.  Now that the video scripts employ [play lists](https://github.com/pingnak/videowebscript/wiki/Play-Lists), it can be done far more flexibly.

I 'skinned' the video player controls, mainly so I could see my shuffle, next and prev controls, in context with the player controls.  If you don't have a folder full of cartoons or stand-alone 'episodes', maybe that seems excessive.  If you play randomly, it does a proper shuffle of the folder, just like the jukebox player does.  You would reduce the size and complexity of the file greatly by removing this 'skinning', and there's a template that demonstrates it.

I basically disabled some things on mobile devices because most of them behave *differently*.  Like browsers made on different, alternate universes, where everyone has beards and wants you to die in agony.

Maybe it's just some things that I'm doing 'wrong'.  It's always hard to tell if you're doing something 'right' in web development.  What works perfectly in five or more 'common' browsers won't work at all in another (usually Internet Explorer).
