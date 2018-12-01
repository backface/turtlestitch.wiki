
Whereas the first two releases "Amsterdam" (1.0) and "Bordeaux" (2.0) were mostly proof-of-concept and prototype releases, with the second version being a complete rework of the first, the new release "Whizzy needle" does not introduce major background changes but adds a lot of improvements and significant changes in user interface and production quality.

In short, there finally is - amongst others - color support, various stitch types, fonts, PNG export and ?? MULTIPLE SPRITES?? support next to a lot of bug fixes - having access to a professional machine really helped in finding all the quirks in the embroidery file encoding process. On the platform side, we added tagging support and remix history.

Our community of users grew surprisingly fast and it turned out there are two major use cases for TurtleStitch:

The first one, and what was intended from the very beginning as reflected by the project name, is of course in creating embroidery patterns. The second one is in creating vector graphics (SVG). It was always possible but honestly, its support was a bit clumsy in the early days. Nevertheless, our users picked it up and used it to create designs they then fed to laser cutters or plotters, I myself started using turtleStitch to create quick sketches and prototypes for generative (design) elements. The new release takes these distinctive use cases into account by re-organizing the categories: 

There is a new category "embroidery" that holds all the blocks dealing with embroidery related functionality, the old "Pen" category holds the block that only makes sense for SVG generation and a new "color" category has the blocks that deal with colors and can be used for both (with different limitations, see below)
has.

If you are coming from an old version of TurtleStitch, the first thing you might notice is that the "move steps in/by" blocks are gone - at least from the block selection. They still exist in the background for compatibility reasons - to keep old projects running - but with this release, we introduce a new concept of stitch segmentation. Instead of assigning segment lenth or number to each "move" or "goto" blocks, you now define a running stitch once (or any other stitch type), and it will be applied to all commands that follow in your script (or until you reset or choose another stitch type). 
Take a look into the "embroidery" category or read more on stitch types below.

So here is what's new and what you should know in more details

##  Color support

Color support is now functional in all exported file formats depending on the format's limitations. DST and EXP embroidery files only encode color change events but do not include further information about the colors itself (We might look into other formats in the future).
You'll also find a new export option "ignore colors during export", in case you want to export a multicolor pattern as a single color pattern.


## Pen category / SVG support

There are blocks to change opacity and pen size and these settings will also be exported as stroke styles into SVG and PNG files. SVG files render the lines strings with linecap round.


## Embroidery category / Stitch type


## Font support



##  turtle menu

All viewing options (show/hide grid, inch/millimeters, etc.) moved to a new "turtle" settings menu. These settings are now persistent (stored in your browser's local storage).

New options include a setting for your preferred background color and default pen color.


## Other new blocks

Operators: PI
Move: point towards x y
Sensing: proxied URL (requests an URL via a CORS proxy running on turtlestitch.org)
Other: zoom to fit 
Pen: pen size (reporter), set opacity to, change opacity by, opacity (reporter)


## tags

On a project's first save into the cloud you now have the option to tag them with tags of your choice. 
Tags for existing projects can only be edited via the cloud platform.
