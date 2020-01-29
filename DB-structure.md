## Naming convention: tables used internally begin names with small "s" letter, fields other than index begin name with small "r" letter. Zero configuration (a.k.a. first run) file is named zeroconf.sql and included in the source code.

## Local SQLite database file contains one master table holding indexes of all the rss channels. Additionaly every single RSS channel has its own table.

### Additionally, to allow users to group channels, there is a table sGroups:
* id - index int field, 
* rgroup - text with the name of the group. This is only the listing of the particular groups created.
Table is prepopulated with the "none" group from start.

### Master table sIndex structure:
* id - index int field, 
* rtable - name of the table holding data per RSS channel.

### Channel table schema:
* id - index int field,
* rgroup - int - this points to the rGroups id field,
* title - text,
* link - text,
* description - text,
* lang - text,
* copyright - text,
* manedit - text,
* webmaster - text,
* pubdate - text,
* lastbuild - text,
* category - text,
* generator - text,
* docs - text,
* ttl - int,
* imgurl - text,
* imgwidth - int,
* imgheight - int,
* skiphrs - text,
* skipdays - text.