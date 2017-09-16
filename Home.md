in the [Release](https://github.com/slowphil/texmacs-win-builder/releases) pages, you may find
# Enriched **TeXmacs for Windows** packages  
with
## A spell checker
If you are looking for an elusive windows version of either Aspell or Hunspell, the spell checkers used by TeXmacs, you are in luck! Here, we bundle Hunspell correctly configured to work with TeXmacs, for your convenience. The spell checker also comes with US-English and French dictionaries already installed.
##  A built-in updater tool
Although Miguel de Benito Delgado implemented all the necessary code in TeXmacs by the end of 2013, it is actually not yet used in the official Windows version. Here I take advantage of Miguel's work to keep you informed whenever I make a new release (and you have the freedom of updating or not).
## Unicode filename capability
The official TeXmacs for windows is presently restricted to use "Windows code pages" encodings for filenames (in contrast of TeXmacs versions for Linux and MacOs which use Unicode, encoded as UTF-8). This may cause some compatibility problems when moving a file between platforms, and even between different "code pages" on Windows. In this version of TeXmacs for Windows, filename are now in proper unicode and you can, for instance, use a filename which contains Chinese characters wherever you live. If I get no negative feedback, I intend to incorporate this change in the main codebase.
## using TeXmacs as an Equation Editor
Together with this version of TeXmacs for Windows, I bundle pdftocairo which enables exporting fragments of TeXmacs documents to many graphical formats, including, in particular, svg.

I also added a TeXmacs plugin which enables using TeXmacs as a fully graphical "equation editor" from within **Inkscape**, or **Libreoffice** ([with this LO extension](https://github.com/slowphil/SVG_and_TeXmacs_for_LibreOffice)) which is very handy when making, for instance, a scientific poster or a presentation. Inside Inkscape of LO documents, such equation objects are perfectly scalable vector graphics which are re-editable at a click. This way, you may obtain beautifully typeset equations _without ever typing any LaTeX code_!

See Edit->Preferences->Convert->Image and the associated help page. Try it!

### More:
Although it is not bundled in the package, I advertise here my [Zotexmacs extension](https://github.com/slowphil/zotexmacs) (also [at Mozilla](https://addons.mozilla.org/fr/firefox/addon/zotexmacs/)) which makes it super easy to use the [Zotero](https://www.zotero.org) bibliographic database tool with TeXmacs.