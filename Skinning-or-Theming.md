# Re-skinning The Output

The JukeboxScript, VideoWebScript and ContactSheet scripts now support a simplified template format.  One html file for the index, and one html file for the player.

Copies of the built-in templates can be found in this folder...

https://github.com/pingnak/videowebscript/tree/master/templates

I include the default template, used in the app, and modified/simplified templates to demonstrate the basics of changing the generated web content's appearance/behavior, and the minimum that needs to be there, for it to work.

You can copy all three, or any one template to a folder, and point the tool at it, and it will use any templates that it finds there, and use its internal template for any that it does not.  The template.css file will be compiled into the others.

## template.css

I broke the 'common' CSS out of the files into an external file that's baked in when the script is run.  So if you have some minor tweaks, like changing font, text size, color scheme, icons, etc., you can just point to a folder containing your own template.css, and the script tool will apply it.

## index_template.html

The index_template.html files have a common format.  It's just basically an empty version of the web page, without the file/folder list, with a few *special* comments.  

    <!--INDEX_SMALL
    (Whatever you put in here gets expanded + translated, for each folder in the project) 
    -->

    <!--FOLDERS_HERE-->
    This is where the index list (in my template, the left list) get expanded.

    <!--INDEX_TOC_FOLDER
    (Whatever you put in here gets expanded + translated, for each folder in the project, above the files it contains) 
    -->

    <!--INDEX_TOC_FILE
    (Whatever you put in here gets expanded + translated, for each file in the project) 
    -->

    <!--INDEXES_HERE-->
    This is where the title list (in my template, the right list) get expanded inline.

## player_template.html

Like the index, with the special contents.  All of the details about opening/playing/skinning the player are contained within.  If the player behaves 'wrong' on a browser, look to the html first.

    <!--INDEX_INDEX
    This is a folder item, stacked on the top of the list of files in this folder.
    -->

    <!--INDEX_FILE
    This is a file with thumbnail
    -->

    <!--INDEX_FILE_NOTHUMB
    This is a file without thumbnail (generate thumbnails was unchecked)
    -->

    <!--INDEXES_HERE-->
    This is where the file+folder list get expanded inline, to visit child folders and play media.

## The 'REPLACE_ME' Tags

The various capitalized labels in the file and folder items get replaced by the tool.  If you compare input to output files, it's pretty obvious what is going on.

## The 'Bad Choices' I Made

Baking the CSS into the html file and embedding icon imagery and relative paths were a choice.  I wanted the folders containing the media and player files to be able to be copied to other media (like from the big NAS to a little notebook drive), without re-invoking tools on it, and to minimize external dependencies, so the html could be used offline.

About half of the CSS comes from the template.css file, and the other half that is more about how the player's bits and pieces work is baked into the html file.

Any given folder is 'stand-alone'.  It works without the rest of the tree.  

The BASH script, as it stands at the moment, does not bridge between folders and sub-folders.  It requires the index.html to navigate.  It has some other shortcomings, like not indenting the little 'table of contents' tree, and not handling some file names rich in 'special' characters, the sort you'd find in regular expressions.

If you re-skin the files, or just want to minimally replace my 'programmer art', then look up 'data URI' in the various kinds of web documentation.  There are gnu tools, like 'base64', and online web tools, as well.  

There is a nice 'optimize.sh' tool in the templates/artwork/wireframe folder that bakes the pngs into just what is needed in the .css file, with base64 and some other nonsense.  Seriously, if you are running Windows, it would be easier to download [Virtualbox](https://www.virtualbox.org/) and a Linux ISO, than to do that in any Windows shell, or just get it into base64 format however you like, and copy/paste the content just right.

For a Debian/Ubuntu/Mint Linux, you'll want these...

sudo apt-get install pngquant optipng

For OS X, with [Homebrew](http://brew.sh)...

brew install pngquant optipng

The pnquant tool is a nice way to turn 24 bit PNGs into smaller, 1,2,4,8 bit pngs.  The optipng tool strips any metadata and tries a bunch of different ways to compress a PNG better, and leaves you with the smallest.

http://en.wikipedia.org/wiki/Data_URI_scheme

Putting the thumbnail files with the videos, well, that was a choice, too.  It was originally to be 'compatible' with a particular, persnickety DLNA server that I no long use, but doing it this way makes it much easier to move or delete video AND thumbnail together.  It's hard-coded that way in the tools, but is easy to change, too.  I provide the means within these tools to remove these files, or just 'sort' the columns in your file browser by 'type', and they should all clump together to copy/remove them, easily.

If your media files have metadata, well, I don't care.  These tools only go by the file names.  I chose speed over thoroughness, when indexing them.  Opening each and every one to read the metadata would take as much time as generating the thumbnails... each time I indexed them.  I personally keep my media files named by their titles, in folders for kinds of titles.

I 'skinned' the video player controls, mainly so I could see my shuffle, next and prev controls, in context with the player controls.  If you don't have a folder full of cartoons or stand-alone 'episodes', maybe that seems excessive.  If you play randomly, it does a proper shuffle of the folder, just like the jukebox player does.  You would reduce the size and complexity of the file greatly by removing this 'skinning', and there's a template that demonstrates it.

I basically disabled the skinning on mobile devices because most of them behave *differently*.  On Apple devices, you can't full-screen (or adjust the volume) of the video yourself.

On Android/Amazon Silk devices, if you don't full-screen *just the video player*, like in my case, where I have to full-screen the containing window with the video player and controls, the thing goes into a wacky mode where the video isn't centered, touching it pans it, etc.  I could probably replace my controls with theirs, only when it's full-screen, but then I don't get my title navigation controls.

Maybe it's just something that I'm doing 'wrong'.  It's always hard to tell if you're doing something 'right' in web development.  What works perfectly in five or more 'common' browsers won't work at all in another (usually Internet Explorer).  Maybe I could just show the browser's controls when it's full screen, and revert back to mine... except Apple, who made 'full screen' video impossible, without their own controls, but their full-screen player is a bit better than mine, I suppose.

The AIR version of VideoWebScript applies a dumb 'heuristic' to try to find frames with 'interesting' content, rather than blank frames, blurred frames, nothing frames.  It tries a few frames at random before it settles on a 'best', or a 'good enough'.  It does this by the size of the file, and obviously won't detect the lead character's face, or whatever.  It takes a little more time, but far less time reviewing for, and correcting those simple errors manually.  If you don't like what it chose, just delete the thumbnail files with unacceptable frames, and the tool will pick something different, next time you run it.  It is noticeably better than the BASH script, which just picks a frame and uses with it, but obviously it can never be perfect.  Frames are picked from the 'middle' portion of the file, skipping regions that generally have titles/credits.  If you make a frame for yourself, name the jpeg file the same as the video, and put it where the video is, the tool won't overwrite it, and your image will appear in the player's index.
