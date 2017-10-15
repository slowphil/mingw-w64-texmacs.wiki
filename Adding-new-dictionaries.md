The program comes with English (en_US) and French (fr_FR) spell-checking dictionaries already installed. You can manually add additional Hunspell dictionaries in the folder TeXmacs\share\hunspell. You can grab such dictionaries at several places :

[The Lyx repository](http://www.lyx.org/trac/browser/lyxsvn/dictionaries/trunk/dicts/) (a bit old)    

[Github sources for LibreOffice dictionaries](https://github.com/LibreOffice/dictionaries)

If you want to make and distribute a version with other dictionaries (and in particular that corresponding to your Locale) it is really easy : just run the [fully automated build environment](https://github.com/slowphil/texmacs-win-builder) ([direct download](https://github.com/slowphil/texmacs-win-builder/releases/download/0.91/texmacs-win-sdk-installer-0.91.7z.exe))

You can also enrich the list of dictionaries by editing the line

`dicts="en_US"`

in the [PKGBUILD](https://github.com/slowphil/mingw-w64-texmacs/blob/master/PKGBUILD) file. You can for instance change it to:

`dicts="en_US de_DE es_AR"`

to add German and Argentinian spanish dictionnaries.

