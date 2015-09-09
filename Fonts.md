SuttaCentral delivers fonts in WOFF2 and WOFF

There are two folders where fonts can be placed, these are 
`static/fonts/free` and `static/fonts/nonfree`

Free fonts should be any font which is a free to use webfont, while nonfree fonts are those fonts we have an right to use on SuttaCentral but have no right to distribute.

Free fonts can be stored in the git repository, nonfree fonts are not under version control, but can be synchronized with the server using invoke tasks.

#Font "Compilation"

As part of the assets build, there is a font "compilation" step. The "raw" font files should be in the TTF format, the simple reason for this is that the majority of font conversion utilities use TTF as the input format.

Fonts must follow a specific naming format, which is:
`FontFamily-Weight-Style.ttf`
Weight and style are both optional and the order is interchangeable. The FontFamily component should use CamelCase, although it can use lowercase and underscores. It must not use dashes.

An example:
`SkolarSuttaWebSmallcaps.ttf`
`SkolarDevanagari-Bold.ttf`

Font files which have been placed in `free` or `nonfree` will be detected, they will be converted to woff2 and woff and placed in `static/fonts/compiled` with a cache-busting name.

A Jinja2 template named `templates/css/fontface.scss` will be used to generate `@font-face` declarations for all local fonts.

## The process to add a new local font

Add the font to `free` or `nonfree`, if added to free, git add and git push it, if added to non-free, use the appropriate invoke task to deploy it to the server. There is no need to include a version in the filename, as modifying file names for the purpose of cache-busting is done automatically.

Also edit `templates/css/fontface.scss`, near the top is a line `{% set font_names = […`, this is a list of names which will be used in css to refer to each fonts. The name must be related to the name of the corresponding file - it only needs to match at the level of alphabetical characters, capitalization, underscores, spaces and dashes are all irrelevant.

## The process to add a new remote font

You can simply edit `templates/css/fontface.scss` and add the @font-face declaration at the end of the file.