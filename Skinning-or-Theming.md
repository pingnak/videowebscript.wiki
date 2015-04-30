# Re-skinning The Output

Copies of the built-in templates can be found in this folder...

https://github.com/pingnak/videowebscript/tree/master/AIR/templates

The JukeboxScript, VideoWebScript and ContactSheet scripts now support a simplified template format.  One html file for the index, and one html file for the player.

I include the default template, used in the app, and modified/simplified templates to demonstrate the basics of changing the generated web content's appearance/behavior.

## index_template.html

The index_template.html files have a common format.  It's just basically an empty version of the web page, with a few *special* comments.  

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

Sticking the CSS in the html file and embedding icon imagery and relative paths were a choice.  I wanted the folders containing the media and player files to be able to be copied to other media (like from the big NAS to a little notebook drive), without re-invoking tools on it.  

Any given folder is 'stand-alone'.  It works without the rest of the tree.

If you re-skin the files, or just want to minimally replace my 'programmer art', then look up 'data URI' in the various kinds of web documentation.  There are gnu tools, like 'base64', and online web tools, as well.  Or you can switch over to linked URIs, pointing to some global folder, if you like.  

http://en.wikipedia.org/wiki/Data_URI_scheme

Putting the thumbnail files with the videos, well, that was a choice, too.  It was to be 'compatible' with a particular, persnickety DLNA server.  It's hard-coded that way in the tools, but is easy to change.

I provide the means within these tools to remove these files, or just 'sort' the columns in your file browser by 'type', and they should all clump together.

If your media files have metadata, well, good for you.  These tools only go by the file names.  I chose speed over thoroughness, when indexing them.  Opening each and every one to read the metadata would take as much time as generating the thumbnails... each time I indexed them.  I personally keep my media files named by their titles, in folders for kinds of titles.

I 'skinned' the video player controls, mainly so I could see my shuffle, next and prev controls, in context with the player controls.  If you don't have a folder full of cartoons or stand-alone 'episodes'.  If you play randomly, it does a proper shuffle of the folder, just like the jukebox player does.  You would reduce the size and complexity of the file greatly by removing this 'skinning'.

I basically disabled the skinning on mobile devices because most of them behave *differently*.  On Apple devices, you can't full-screen (or adjust the volume) of the video yourself.

On Android/Amazon Silk devices, if you don't full-screen *just the video player*, like in my case, where I have to full-screen the containing window with the video player and controls, the thing goes into a wacky mode where the video isn't centered, touching it pans it, etc.  I could probably replace my controls with theirs, only when it's full-screen, but then I don't get my title navigation controls.

Maybe it's just something that I'm doing 'wrong'.  It's always hard to tell if you're doing something 'right' in web development.  What works perfectly in three or more 'common' browsers won't work at all in a hundred other browsers.  Maybe I could just show the browser's controls when it's full screen, and revert back to mine... except Apple, who made 'full screen' video impossible, without their own controls.

