If you want this library to have maximum performance and minimum size, try steps below. For very advanced users only, I assume you can cope with `JavaScript`, `jQuery`, `CSS`, `Bootstrap` and `HTML`. Be very careful, if you make even the slightest accidental mistake script may not work.

### Better performance

* If you know how to speed up some functions, do it! (and let me know by opening a new issue)
* Delete all unused functions, variables and other fragments of unused code
* Cache most using jQuery selectors

### Smaller file size

* Delete all comments
* Delete `ChannelDatabase_Array` and appropriate fragments of code if you use external "Channel Database" file
* Create additional variables with basic URL path for `ChannelDatabase`, `ChannelGalleries_Array`, `ThemesCSS`, `TopUserLogo`, `EmptyCornerBackground` and `MOTDAutoLogo_Array` arrays to shorten all entries
* Change the most common variables and functions names to shorter
* Mask the code (delete all tabulations, unnecessary empty lines, spaces etc.)

### Faster loading

* Find as fast server as possible and upload all necessary files (JS, CSS, images) to it (remember to change all URL paths in the library!)