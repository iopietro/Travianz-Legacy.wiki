**Database Compatibility**

[MariaDB](https://downloads.mariadb.org/) from version 10.1 and [MySQL Community Server](https://dev.mysql.com/downloads/mysql/) from version 5.7 may have compatibility issues, since these versions changed the auto-typecasting of inserted data from forgiving to strict mode. This means that if you try to insert a number enclosed in quotes (`"1"`) into an integer column, you'll get an error. There's a lot of such code within this project, although all is being tested on these versions as well and the game seems to work fine and right now.


***


**In-game Nuisances**
* crop consumption can be held at the same level at a certain speed using rapid page refreshes (see [Issue #253](https://github.com/Shadowss/TravianZ/issues/253))