In this repo I build enriched **TeXmacs for windows** packages with
## A spell checker
The windows version of the spell checker used by TeXmacs is not easy to find and it must also be installed properly for TeXmacs to find it. Here, this is already done for your convenience. The spell checker also comes with a US-English and French dictionaries already installed.
##  A built-in updater tool
Although Miguel de Benito Delgado implemented all the necessary code in TeXmacs by the end of 2013, it is not yet actually used in the official Windows version. Here I take advantage of this so that you will keep informed of new releases I make at this place (and you have the freedom of updating or not).
## Unicode filename capability
Up to now TeXmacs for windows was restricted to use "Windows code pages" encodings for filenames, in contrast of TeXmacs versions for Linux and MacOs which use Unicode (encoded as UTF-8). This could have caused some compatibility problems when moving a file between platforms (and even between different "code page" on Windows). This is now fixed and TeXmacs for windows can, for instance, use a filename which contains Chinese characters wherever you live.
## Enhanced image export
