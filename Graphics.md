# Overview
As we are bound to the console, all graphics take the form of ASCII text and are limited to 16 preset colors.

# Image File Format
Image files are simple text files with a special format.  Each "pixel" within an image is defined by \<Character>\<ForegroundColor>\<BackgroundColor> where \<ForegroundColor> and \<BackgroundColor> are hexadecimal values.  When \<BackgroundColor> is any character outside the hexadecimal range (0-F), it is considered to be transparent.   \<ForegroundColor> must be a hexadecimal value except when the character is a space( ) in which case it is considered transparent.  Hexadecimal values can be specified with upper or lower case letters.  There is currently no image editor for this file format so you have to create it manually.  One strategy is to create the image first and then fill in the colors.

## Example 1 A Castle
Characters Only
<pre>
 _   |~  _
[_]--'--[_]
|'|""`""|'|
| | /^\ | |
|_|_|I|_|_|
</pre>

And with colors
<pre>
   _fx         |fx~fx      _fx
[fx_fx]fx-fx-fx'fx-fx-fx[fx_fx]fx
|fx'fx|fx"fx"fx`fx"fx"fx|fx'fx|fx
|fx   |fx   /fx^fx\fx   |fx   |fx
|fx_fx|fx_fx|fxIfx|fx_fx|fx_fx|fx
</pre>