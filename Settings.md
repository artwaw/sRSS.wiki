## Settings are stored using QSettings as the most platform transparent method.
Please refer to the Qt QSettings for Widget based application documentation.
In short: on Windows settings are stored in registry, on macOS in accociated .plist file and on Linux in conf/ini textfile.

## Stored data:
* posX - integer; x coordinate of the main window on closing
* posY - integer; y coordinate of the main window on closing
* width - integer; width of the main window on closing
* height - integer; height of the main window on closing
* dbfile - string; location and name of the database file
* cache - string; location of the cache
* envelopes - bool/integer; (should enveloped items be cached?)
* downloads - string; default location where to place downloads
* askdownload - bool/integer; (should ask about where to download each item?)
* autocheck - bool/integer; (should automatically update channels?)
* autointerval - integer; (autocheck interval [min])
* honor - bool/integer; (should honor skip days and skip hours parameters if included in the channel?)
